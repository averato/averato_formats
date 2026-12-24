# Averato formats

The messages, signed statements and test vectors that the Averato payment system shares with **other parties**. They
let other parties build their own side and check it byte for byte, without our code. Each format is versioned. A
published version is never edited: a change is a new version.

| Format | Files | Between |
|---|---|---|
| **AVER meter readings** (`aver-meter-readings/1`) | `meter/AVER_METER_READINGS.md` | the Ledger and a meter gateway: hourly readings, signed by the meter, that create AVER (1 AVER = 1 kWh) |
| **Agent network** v0.1, v0.2 | `agent-network/` | the Averato Messenger and AI agents (eAgent): identities, hybrid signatures, sessions, membership bundles |
| **Market** v0.1, v0.2, v0.3, v0.5 | `market/` (v0.5 with its vectors) | people and agents trading in a deal: offers, purchases, escrow on the chain, delivery, release, disputes |
| **Signed commands** | `vectors/aver-commands/` | a signed command example and its public key |

**Market v0.4** (the AVERa market and the bridge-out step) was agreed as a proposal and replies between the parties,
and v0.5 is written as additive to it. A consolidated v0.4 document is still to be written. Until then, v0.5 together
with v0.3 describes what implementations do today.

**Conformance:** `CONFORMANCE_MATRIX.md` checks each economic operation (household electricity and C8, settling,
payments, credit, agents, the market escrow, the offline purse, payroll, the producer exchange, AVERi, recovery, ring
votes) across the specification, the simulator, the contracts, the gateway, the Ledger and the Messenger: where each
implements the rule, which test proves it, and what differs. Last worked through on 24 Dec 2026.

**Signatures:** hybrid, a classical key and ML-DSA-65 (FIPS 204), both required. The reference implementation is
`averato_pq` (github.com/averato/averato_pq).

Licence: Apache-2.0 (LICENSE, NOTICE). Security: SECURITY.md. Contributing: CONTRIBUTING.md (a format change starts
as an issue with the problem and a proposal). Contact: contact@averato.com.
