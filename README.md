# Ward

**On-Chain Hierarchical Object-Capability (OCap) Vaults, Token-Bucket Rate Limiters & Monotonic Sub-Delegation Firewall for `gnomcp` AI Agents and DAO Treasuries on Gno.land (`onyx-1`).**

---

## Why Ward Exists — Upgrading Beyond Single-Hop `auth.MsgCreateSession`

As AI agents interact with Gno.land via `gnomcp`, giving an agent raw EOA keys is catastrophic: a single prompt injection can drain an entire wallet in one block.

Gno's protocol-level `auth.MsgCreateSession` (PR #5307) takes an important first step with flat, single-hop EOA-to-session lifetime `spend_limit` keys on dev/testnet. However, multi-agent organizations and DAO treasuries need **application-layer programmable capability containment** that works today on `onyx-1` and `gnoland-1`:

| Security Dimension | Flat `auth.MsgCreateSession` (PR #5307) | **Ward** (`p/ocap` + `r/ward`) |
| --- | --- | --- |
| Delegation topology | Flat 1-hop (`EOA -> Session Key`) | **Multi-hop monotonic trees** (`DAO -> Coordinator -> Worker -> Sub-Worker`, depth up to 8) |
| Sub-delegation safety | None | **Mathematical attenuation (`ocap.CheckAttenuation`)** — `child <= parent` on ALL 8 caveat dimensions |
| Velocity / burst control | Lifetime total only (drainable in 1 block!) | **Deterministic integer Token-Bucket + Per-Tx ceiling** enforced atomically across the entire ancestor chain |
| Sibling Sybil defense | None | **Shared ancestor consumption** — sibling workers cannot combine bursts to exceed their Coordinator's bucket |
| Cross-realm scoping | Coarse msg-level | **Composable `VerifyAndConsume(cross(cur), ...)` firewall** verifying `cur.Previous().PkgPath()` + exact function allowlist |
| Kill-switch / Revocation | Single session revoke | **1-click cascading DFS subtree revocation** + **Emergency Vault Freeze** straight from `gnoweb` |
| Forensic observability | Reverted tx disappears | **Non-reverting forensic telemetry** (`TryExecuteTransfer` / `VerifyAndConsume`) persists `BLOCKED_*` exploit logs on-chain |
| Agent & Human UX | CLI only | **Zero-backend `gnoweb` v1.6+ Console** (inline base64 SVG delegation trees, radial gauges, forensic strip) + **`gnomcp` JSON Policy Manifest** |

---

## Architecture

```mermaid
flowchart TD
    DAO["Vault Owner / DAO Treasury"] -->|"Grant (L1)"| COORD["Cap #1: Coordinator Agent<br/>Max/Tx: 250k | Bucket: 500k | Depth: 2"]
    COORD -->|"SubDelegate (L2)<br/>CheckAttenuation"| W1["Cap #2: Bounty Worker<br/>Realm: ward_bounty | Func: PayTask"]
    COORD -->|"SubDelegate (L2)<br/>CheckAttenuation"| W2["Cap #3: Research Worker<br/>Realm: native | Max/Tx: 80k"]
    W2 -->|"SubDelegate (L3)<br/>Leaf Depth=0"| ROGUE["Cap #4: Compromised Sub-Agent<br/>1-Click DFS REVOKED"]

    W1 -->|"PayTask(cross(cur), ...)"| BOUNTY["r/ward_bounty<br/>(Any 3rd-Party Realm)"]
    BOUNTY -->|"VerifyAndConsume(cross(cur))<br/>auth via cur.Previous().PkgPath()"| FW["r/ward Firewall Engine<br/>Atomic Ancestor Chain Check"]
    FW -->|"ALLOWED / BLOCKED_*"| AUDIT["Immutable AVL Forensic Log<br/>+ gnoweb Inline SVG Console"]
```

### Package Layout

| Package | Kind | Purpose |
| --- | --- | --- |
| [`p/ocap/`](p/ocap/) | Pure (`/p/`) | Zero-state `Caveat` model, strict monotonic `CheckAttenuation(parent, child)`, canonical `NormalizeFuncsCSV`, and overflow-safe 64-bit integer `TokenBucket`. Reusable by any Gno realm. |
| [`p/svgui/`](p/svgui/) | Pure (`/p/`) | Zero-state `gnoweb` CSP-compliant inline SVG library (`data:image/svg+xml;base64,...`): hierarchical `RenderDelegationTree`, radial `RenderBucketGauge`, forensic `RenderAuditStrip`, strict `XMLEscape`, fixed high-contrast hex palette. |
| [`r/ward/`](r/ward/) | Realm (`/r/`) | Core stateful vault manager, multi-hop capability tree (`*avl.Tree` indexed), atomic ancestor-chain firewall (`ExecuteTransfer`, `TryExecuteTransfer`, `VerifyAndConsume`), DFS `RevokeSubtree`, `EmergencyFreeze`, and 4-route `gnoweb` v1.6+ console. |
| [`r/ward_bounty/`](r/ward_bounty/) | Realm (`/r/`) | Live composable demo target realm proving **5-line cross-realm integration** with `ward.VerifyAndConsume(cross(cur), capID, "PayTask", reward)`. |

---

## 5-Line Cross-Realm Firewall Integration

Any Gno.land realm can protect privileged functions with Ward's hierarchical OCap firewall without implementing rate limits, delegation trees, or audit logs itself:

```go
import "gno.land/r/warddev/ward"

func PayTask(cur realm, taskID uint64, capID uint64, worker address) (bool, string) {
    task := getTask(taskID)
    ok, reason := ward.VerifyAndConsume(cross(cur), capID, "PayTask", task.reward)
    if !ok {
        return false, reason // Ward persists BLOCKED_* forensic telemetry on-chain
    }
    // Proceed with Checks-Effects-Interactions payout...
}
```

Ward cryptographically authenticates the calling realm via `cur.Previous().PkgPath()` (never a caller-supplied string) and verifies transaction origin against `cap.grantee`, enforcing every bound along the capability's full ancestor chain.

---

## `gnomcp` AI Agent Workflow

An AI agent connected via `gnomcp` can discover its exact live permissions and remaining burst capacity before submitting a transaction:

1. **Markdown / Human + Agent Render**:
   ```text
   gno_render gno.land/r/<namespace>/ward:agent/<agent_bech32>
   ```
   Returns a sanitized table + machine-readable `json` policy manifest containing `cap_id`, `status`, `target_realm`, `allowed_funcs`, `max_per_tx`, live refilled `bucket_remaining`, `allowance_left`, and `expires_at_unix`.
2. **Typed Zero-Gas Structured Eval (`vm/qeval_json`)**:
   ```text
   gno_eval gno.land/r/<namespace>/ward 'GetAgentPolicy(address("g1..."))'
   ```
   Returns a pure `AgentPolicySnapshot` Go struct value copy directly from the VM without string JSON overhead.

---

## Live `onyx-1` Deployment Links (Verified On-Chain)

- **Demo Video (2m 43s HD Walkthrough)**: https://youtu.be/wd22Kf_vLD0
- **DoraHacks Gnome Tavern Submission**: https://dorahacks.io/build/52452

All four packages and ten live demonstration transactions (3-level delegation tree, allowed transfer, live blocked prompt-injection drain, cross-realm `ward_bounty` settlement, and cascading DFS revoke) are live on Gno.land **`onyx-1`** (`Blocks 1499163–1499289`):

- **Ward Operations Console**: https://onyx.testnets.gno.land/r/g19qemss87e5mw20naq3734fk2uhh2vws9wkvxzt/ward
- **Live Vault #1 Delegation Tree, Gauges & Forensic Audit**: https://onyx.testnets.gno.land/r/g19qemss87e5mw20naq3734fk2uhh2vws9wkvxzt/ward:vault/1
- **Capability #1 Attenuation Inspector**: https://onyx.testnets.gno.land/r/g19qemss87e5mw20naq3734fk2uhh2vws9wkvxzt/ward:cap/1
- **Machine-Readable `gnomcp` Agent Manifest**: https://onyx.testnets.gno.land/r/g19qemss87e5mw20naq3734fk2uhh2vws9wkvxzt/ward:agent/g1cyqjygqwwen3tcgxu8fgvqw9emxghrtncugr2u
- **Composable Cross-Realm Bounty Demo (`ward_bounty`)**: https://onyx.testnets.gno.land/r/g19qemss87e5mw20naq3734fk2uhh2vws9wkvxzt/ward_bounty
- **Pure Reusable Libraries**:
  - `gno.land/p/g19qemss87e5mw20naq3734fk2uhh2vws9wkvxzt/ocap` (Block `1499163`, tx `u9OiXqd07KZOX/3p+3eBlRH7J22wQYsnl0NgCGdBx/4=`)
  - `gno.land/p/g19qemss87e5mw20naq3734fk2uhh2vws9wkvxzt/svgui` (Block `1499164`, tx `ikZveWjM0T3mf4i7ANnxwZMOGw7lJY8NBQRhomGYIUQ=`)

### Key Live Proof Transactions (`onyx-1`)
| Step | Block | On-Chain Event | TX Hash |
|---|---:|---|---|
| Deploy `r/ward` | `1499165` | `status: live` | `kOicH5my4+Rx2wyX0807Gj2oVWi+CnN1HZ+efZ+K2Sg=` |
| Deploy `r/ward_bounty` | `1499166` | `status: live` | `dhYNpEyOcxzm0xulnigACug2j71QgdloVQfYdNRG6Os=` |
| Create Vault #1 & Deposit `2 GNOT` | `1499202–1499203` | `VaultCreated`, `VaultDeposited` | `C7oc6xGh6OR3CapKzELZdgZuUGuY2djkylDNzGv7xos=` |
| Grant 3-Level Delegation Tree (`#1 -> #2, #3 -> #4`) | `1499204–1499207` | `CapabilityGranted`, `CapabilitySubDelegated` | `WF5VZg0n5orNw7vAXuO4yGSdWtDfMaNZnkrDLjyRxBI=` |
| **Live Prompt-Injection Drain Blocked** (`1,000,000 > 40,000 ugnot`) | `1499209` | `ExecutionBlocked (BLOCKED_PER_TX)` | `PM2HmMYpagM0lLV7UbFb5n1YTuFUkphst52eEZufPd0=` |
| **Live Cross-Realm `ward_bounty` Settlement** (`60,000 ugnot`) | `1499211` | `FirewallApproved` + `TaskPaid` | `6nmbLrP32z9QW9x474Avn4c9GvQiesG1wsnDIvFOAjU=` |
| **1-Click Cascading DFS Revoke** (Cap `#4`) | `1499212` | `CapabilitySubtreeRevoked` | `iZgiYYopihkP1P2RU4jSF9rRajP2M6/fvaDLDsSM16o=` |
| **Live Cross-Realm `ward_bounty` Over-Limit Block** (`200,000 > 100,000 ugnot`) | `1499289` | `ExecutionBlocked (BLOCKED_PER_TX)` | `QuSRpg0jP9mIaHg7Deb7+k1viP2u8ujPHLVRnN9jSoU=` |

---

## Interrealm v2 & Security Audit Compliance

Ward is engineered from day one against Gno.land's 2026 `onyx-1` Interrealm v2 security model:

- **Class 1a/1b (`cur`-disclosure)**: Never passes `cur` as a secondary argument to external code; all cross-realm calls use explicit `cross(cur)`.
- **Class 2 (designation-forgery)**: Zero raw `caller address` or `pkgPath string` identity parameters; every entrypoint authenticates via `cur.Previous()`.
- **Class 3/4 (impl-substitution & closed-over authority)**: Zero caller-supplied interfaces or function callbacks stored or invoked under realm authority.
- **Payment-Guard Trichotomy**: `Deposit` and `PostTask` enforce `cur.Previous().IsUserCall()` (rejecting `MsgRun` ephemeral realms) and strictly validate `unsafe.OriginSend()`. Both realms expose guarded `Withdraw` / `CancelTask` so user funds can never lock.
- **Safety Hypothesis (A/B/C)**: All stateful structs (`Vault`, `CapNode`, `AuditEvent`, `Task`) are realm-declared with unexported fields; all package `*avl.Tree` variables are unexported; all getters return immutable value snapshots (`*Snapshot`) with zero leaked interior pointers.
- **Determinism & Overflow Safety**: Pure 64-bit integer arithmetic (`int64`/`uint64`) everywhere; zero floats, zero architecture-dependent `int` limits, overflow-proof ceiling division in `TokenBucket.Remaining`, zero bare Go maps in state or `Render()`.
- **`gnoweb` XSS & CSP Defense**: Every user string passes through `gno.land/p/nt/markdown/sanitize/v0` + literal `$` escaping (`\$`), every SVG string passes through `svgui.XMLEscape`, zero raw HTML, zero hidden form inputs (transparent `readonly="true"` IDs), zero external image URLs (100% `data:image/svg+xml;base64,...`), bounded AVL pagination (`<= 25`).

---

## Local Testing & `onyx-1` Deployment

### Run Full Unit & Integration Test Suites

```bash
# Pure OCap caveat & token-bucket adversarial suite
gno test -v ./p/ocap

# Inline SVG & XSS escaping suite
gno test -v ./p/svgui

# Core Ward realm (vaults, multi-hop attenuation, prompt-injection throttle,
# sibling Sybil defense, DFS cascade revoke, cross-realm spoofing, Render XSS)
gno test -v ./r/ward

# End-to-end cross-realm integration (ward_bounty -> ward)
gno test -v ./r/ward_bounty
```

### Deploy & Seed Live Demo on `onyx-1`

```bash
chmod +x scripts/deploy_onyx.sh
NAMESPACE=<your_namespace_or_g1_addr> KEY_NAME=<your_gnokey_name> ./scripts/deploy_onyx.sh
```

The script stages a temporary copy with `warddev` replaced by `$NAMESPACE`, deploys `p/ocap -> p/svgui -> r/ward -> r/ward_bounty` idempotently, and seeds a live 3-level delegation tree, allowed payout, simulated prompt-injection block, cross-realm bounty settlement, and cascading subtree revocation.

---

## 3–6 Month `gnoland-1` Mainnet Retention Roadmap

| Phase | Timeline | Milestone |
| --- | --- | --- |
| **Phase 1 — Mainnet Hardening** | Month 1 | Formal audit of `p/ocap` & `r/ward`, `gnoland-1` genesis deployment, GRC20 (`p/nt/grc20/v0`) multi-asset capability vaults alongside native `ugnot`. |
| **Phase 2 — Native `gnomcp` Policy Plugin** | Months 2–3 | Open-source MCP middleware reading `GetAgentPolicy` via `vm/qeval_json` to pre-flight AI agent tool calls locally before spending gas, plus automatic retry backoff from `TokenBucket.SecondsUntilAvailable`. |
| **Phase 3 — DAO & Governance Integration** | Months 3–4 | Drop-in `r/gov/dao` executor adapter letting DAOs allocate streaming operational budgets to sub-committees and autonomous agent swarms without repeated governance votes. |
| **Phase 4 — Session-Key Bridge & Ecosystem SDK** | Months 5–6 | Hybrid bridge combining protocol-level `auth.MsgCreateSession` gasless UX with Ward's hierarchical OCap trees, plus 1-line `ward` guard templates for DeFi, bounty boards, and AI agent marketplaces on `gnoland-1`. |
