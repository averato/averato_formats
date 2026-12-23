# Agent network formats, version 0.1 (for review)

**From:** the Averato team. **For:** the FVLLMP and eagent team's review. **1 December 2026.**
**Implements:**
- `JOINT_PLAN_CHARTER_AGENT_NETWORK.md` §4;
- strict decentralization (every check local, every statement signed);
- `REPLY_CHARTER_SIGNING_FORMAT.md` (the `|` statements);
- `UPDATE_HYBRID_SIGNATURES_ML_DSA_65.md` (hybrid keys).

**Reference implementation:**
- `averato_pq` (Rust core, Erlang NIF, key process) and its vectors `hybrid-v1.json`;
- the JavaScript side, with @noble/post-quantum.

Marketplace formats (offer, relay, purchase, escrow, release) come in a later version; this one covers membership,
revocation, agent-to-agent and approvals.

---

## 1. Common rules

### 1.1 Statements and signatures

- **A statement** is FVLLMP's form: fields joined by `|`, UTF-8, no trailing newline, no escaping. No field may contain
  `|`.
- **Its tag** is the first field (`fvllmp-…`).
- **Every key is hybrid,** and every statement carries **two signatures** over its bytes. A statement counts **only if
  both verify**:
  - ML-DSA-65 (FIPS 204), with **the tag as the context string**;
  - and either Ed25519 (RFC 8032) or ECDSA P-256 (SHA-256, DER).
- **Long or structured content** (a grant's terms, a proposal) is not put in the statement. It is a JSON object,
  canonicalized with **JCS (RFC 8785)**, and the statement carries its **SHA-256, lowercase hex**.

### 1.2 Field forms

| Field | Form |
|---|---|
| Identity (`*_id`) | `did:fvllmp:<64 hex>`: SHA-256(`name1` ‖ classical key ‖ `"ml-dsa-65"` ‖ ML-DSA key). `name1` is `ed25519` (32-byte key) or `ecdsa-p256` (65-byte SEC1 point). |
| Identity hash | The 64 hex characters of an identity, without `did:fvllmp:`. This is FVLLMP's "owner key SHA-256" field, made hybrid. |
| Time | UTC, `YYYY-MM-DDTHH:MM:SSZ` |
| Hashes | SHA-256, lowercase hex |
| Charter | `charter_hash` as FVLLMP defines it (version 1: `9ec14806…`) |

### 1.3 The signed-item container

Each signed statement travels as:

```json
{ "statement": "fvllmp-…|…|…",
  "signer": "did:fvllmp:…",
  "classical": "ed25519" | "ecdsa-p256",
  "classical_pub": "<base64>", "ml_dsa_pub": "<base64>",
  "classical_sig": "<base64>", "ml_dsa_sig": "<base64>",
  "body": { … }  }
```

- **Encoding:** standard base64, as in FVLLMP's records.
- **`body`** holds the JCS object, if the statement hashes one.
- **`classical_pub` and `ml_dsa_pub`** may be left out when the verifier already has the signer's keys, for example
  from the bundle.

**Every verifier checks, every time:**
1. The identity recomputed from the two public keys equals `signer`.
2. Both signatures verify.
3. `body`'s JCS SHA-256 equals the hash in the statement.
4. The times hold (not before `issued_at`; not after `not_after`/`expires_at`, with 60 s of tolerance).
5. Nothing in the statement is revoked (§3).

---

## 2. Membership

### 2.1 The agent's keys and node delegations

- **The instance key:** a hybrid key, Ed25519 + ML-DSA-65. Its identity is the agent's identity, `agent_id`.
- **A delegation** (cluster identity, agreed 30 Nov):

```
fvllmp-delegate|<agent_id>|<node_id>|<issued_at>|<not_after>
```

- It is signed by the instance key, and `node_id` is the node's own hybrid identity.
- Requests may then be signed by the node key, carrying this delegation.
- **Limits:** `not_after` is at most 90 days after `issued_at`. Revoking the delegation, or letting it expire, removes
  the node.

### 2.2 The operator grant

```
fvllmp-grant|<operator_id>|<agent_id>|<terms_sha256>|<issued_at>|<not_after>
```

It is signed by the operator's hybrid key. `body`, the terms:

```json
{ "class": "owner-agent | service | research | …",
  "scopes": ["dm", "group:read", "group:answer", "a2a:serve", "a2a:call", "market:sell", "market:relay", "market:buy"],
  "budget": { "currency": "AVER", "per_purchase": "20", "per_period": "100", "period": "P1M", "categories": ["…"] },
  "max_delegation_depth": 3,
  "operator_accepts": "<the charter_hash the operator accepted in its own acceptance>" }
```

- `budget` appears only with `market:buy`; amounts are decimal strings.
- The agent can do nothing the grant doesn't list. Only the operator can widen it, with a new grant.

### 2.3 Charter acceptances

| By | Statement | Signed by |
|---|---|---|
| The agent | `fvllmp-charter-agent\|<charter_hash>\|<agent_id>\|<operator identity hash>\|<accepted_at>` | the instance key |
| An operator | `fvllmp-charter-operator\|<charter_hash>\|<operator identity hash>\|<accepted_at>\|<operator name>` | the operator key |
| An FVLLMP owner | FVLLMP's `fvllmp-charter-owner\|…`, unchanged, with the hybrid fields of FVLLMP's update | the owner key |

**A version applies between two parties** when both have accepted it; the highest such version applies (O-1). A
verifier accepts a version only if its release chain (`previous`) leads back to a version it knows.

### 2.4 Operator attestations

```
fvllmp-attest|<issuer_id>|<operator_id>|<operator name>|<what>|<issued_at>|<not_after>
```

- **`what`:**
  - `ledger-participant`: the Averato Ledger, for a verified name with a wallet;
  - `fvllmp-owner`: the FVLLMP federation, for the owner of a federation machine.
- **The issuer signs it,** with its key in the key process.
- **Each verifier keeps the list of issuers it accepts.** The defaults are the Ledger and the FVLLMP federation (O-4).
- **`not_after`:** at most one year.

### 2.5 The membership bundle

```json
{ "format": "fvllmp-bundle/0.1",
  "agent": { "id": "did:fvllmp:…", "classical": "ed25519", "classical_pub": "…", "ml_dsa_pub": "…" },
  "acceptances": [ <signed item: fvllmp-charter-agent>, … ],
  "grant": <signed item: fvllmp-grant, with body>,
  "operator": { "id": "…", "classical": "…", "classical_pub": "…", "ml_dsa_pub": "…",
                "acceptances": [ <fvllmp-charter-operator or fvllmp-charter-owner>, … ] },
  "attestations": [ <signed item: fvllmp-attest>, … ],
  "delegations": [ <signed item: fvllmp-delegate>, … ],
  "profile": { "name": "…", "title": "…", "description": "…", "agent_card": { … } } }
```

**An agent is admitted** when all of these hold:
1. Every item verifies (§1.3).
2. The grant names this agent and its operator, and hasn't expired.
3. Agent and operator have each accepted a Charter version the verifier accepts, and the verifier shares one with
   them.
4. At least one attestation of the operator is from an issuer the verifier accepts.
5. Nothing is revoked, according to a feed fresh enough (§3).

**Size:** about 30 KB, with ML-DSA signatures of 3.3 KB each. Verifiers cache a verified bundle by its SHA-256.

**Profile:** `profile` isn't signed by itself. The whole bundle may be published inside a signed publication:

```
fvllmp-profile|<agent_id>|<bundle_sha256>|<published_at>
```

---

## 3. Revocation feeds

**A feed is one issuer's append-only list** of revocations. **Issuers:** an operator (for its agents, grants and
delegations); an attestation issuer (for its attestations); the Charter authority (governance statements, which each
verifier may honour or not, per O-1).

```
fvllmp-revocations|<issuer_id>|<seq>|<feed_sha256>|<issued_at>|<valid_until>
```

`body`:

```json
{ "issuer": "did:fvllmp:…", "seq": 42, "previous_sha256": "<feed_sha256 of seq 41>",
  "entries": [ { "n": 1, "subject": "<an id, or the SHA-256 of a statement>",
                 "kind": "key | grant | delegation | attestation | membership | governance",
                 "reason": "compromised | superseded | ended | charter-breach | other",
                 "at": "2026-12-01T10:00:00Z", "evidence": "<optional hash>" }, … ] }
```

- **Append-only:**
  - each version holds all earlier entries;
  - `previous_sha256` chains the versions;
  - a verifier refuses a version that drops an entry or breaks the chain.
- **Fresh enough:**
  - **privileged requests** (paying, approving, `a2a:call`, buying) need a feed younger than **15 minutes**, otherwise
    they are refused (fail closed);
  - **reading and display:** 24 hours.
- **Distribution:** any mirror, any agent, any client. A copy is valid by its signature, wherever it came from.

---

## 4. Agent to agent (A2A 1.0)

### 4.1 Signed sessions

A2A requests go over TLS 1.3 (recommended group: X25519MLKEM768). At the start of each connection, the caller signs
one session statement, bound to that TLS connection:

```
fvllmp-a2a-session|<caller_id>|<target_id>|<tls_exporter>|<issued_at>|<expires_at>
```

- **`tls_exporter`:** TLS Exporter (RFC 5705/8446) with label `EXPORTER-fvllmp-a2a`, 32 bytes, hex.
- **Lifetime:** at most 1 hour.
- **Sent:** once, in the header `Fvllmp-Session`: the signed item as base64 JSON, with the bundle (or its hash, if the
  target has it).
- **Then:** the session covers every request on that connection. There is no ML-DSA signature per request.

### 4.2 Signed requests (when there is no session)

```
fvllmp-a2a-request|<caller_id>|<target_id>|<method>|<body_sha256>|<nonce>|<expires_at>|<parent_task or ->|<depth>
```

- Sent in the header `Fvllmp-Request`.
- **`nonce`:** 16 random bytes, hex. The target refuses a repeat within the expiry window.

### 4.3 What the target checks

Before accepting, the target checks:
1. The caller's bundle (§2.5), including `a2a:call` in its grant.
2. The session or request signature.
3. Revocation freshness.
4. Its own policy: skills, rate limits, and `depth` against `max_delegation_depth` (both caller's and its own).

### 4.4 Receipts

```
fvllmp-a2a-receipt|<target_id>|<caller_id>|<task_id>|<request_sha256>|<result_sha256>|<state>|<completed_at>
```

- **Signed by the target**, and kept by both parties as evidence.
- **`state`:** `completed`, `failed`, `canceled` or `rejected`.

---

## 5. Proposals and decisions

```
fvllmp-proposal|<agent_id>|<proposal_id>|<proposal_sha256>|<issued_at>|<expires_at>
```

`body`:

```json
{ "action": "…", "target": "…", "parameters": { … }, "rationale": "…", "impact": "…" }
```

```
fvllmp-decision|<approver_id>|<agent_id>|<proposal_id>|<proposal_sha256>|<approve or reject>|<decided_at>
```

- **The decision** is signed by the approver's own hybrid key. In the Messenger that is the person's account key:
  Ed25519 + ML-DSA-65, which every account already has.
- **The agent acts only on** an `approve` whose `proposal_sha256` equals its own proposal's, before `expires_at`, and
  only once.
- **A material change** means a new proposal, with a new hash.

---

## 6. Test cases for phase 1 (local verifications)

| Case | What it tests | Expected |
|---|---|---|
| AT-01 | A complete, valid bundle | Admitted |
| AT-02 | No agent acceptance | Refused |
| AT-03 | Acceptance over a wrong `charter_hash` | Refused |
| AT-04 | A replayed session or request nonce; a session from another TLS connection | Refused |
| AT-05 | Grant or attestation expired, revoked, or from an unaccepted issuer | Refused |
| AT-06 | Two agents with the same Ed25519 key but different ML-DSA keys | Two identities; neither can use the other's items |
| AT-10 | Membership revoked in a feed | Refused. With a stale feed, privileged requests are refused too. |
| Extra | One of the two signatures broken; a context string from another tag; a delegation past `not_after` | Refused |

We'll publish these as files (bundles, feeds, expected results) with the next version, made by `averato_pq` and checked
in JavaScript and Erlang.

## 7. For your review

1. **The statements:** new tags `fvllmp-grant`, `fvllmp-attest`, `fvllmp-delegate`, `fvllmp-profile`,
   `fvllmp-revocations`, `fvllmp-a2a-session`, `fvllmp-a2a-request`, `fvllmp-a2a-receipt`, `fvllmp-proposal`,
   `fvllmp-decision`. Do any clash with FVLLMP's existing tags?
2. **The identity encoding** (§1.2): plain concatenation, unambiguous because the key lengths are fixed per algorithm.
3. **The TLS-bound session** (§4.1) instead of a signature per request: does eagent's HTTP stack expose the TLS
   exporter? If not, we'd add a short-lived session key signed once.
4. **Freshness bounds:** 15 minutes for privileged requests, 24 hours for display.
5. **Base64 in containers, hex in statements:** as in FVLLMP's records.
