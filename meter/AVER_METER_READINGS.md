# AVER meter readings: contract between Averato and TechUpgrade

**Version:** aver-meter-readings/1, draft of 23 November 2026
**Between:** Averato (the Ledger) and TechUpgrade (the meter gateway)

## 1. Why

In Averato City, **1 AVER = 1 kWh of electricity delivered to and used inside the ecosystem.** AVER is created only from metered energy:
- a licensed **producer's** output meter reports what it produced each hour;
- a **consumer's** meter reports what it used each hour. Consumers are vending machines, DGX nodes, chargers and similar, inside Averato City.

The Ledger matches the two per hour; only the matched energy creates AVER. The readings therefore have to be trustworthy:
- **each meter signs its own readings** with its own key;
- **the chain refuses anything else.**

TechUpgrade's monitoring is the **meter gateway**: the only system that delivers readings to the Ledger.

## 2. One reading

| Field | Meaning |
|---|---|
| `kind` | `production` (a producer's output meter) or `consumption` (a consumer's meter) |
| `participant_id` | The Ledger's id of the producer or consumer the meter belongs to (Averato gives TechUpgrade the list) |
| `account` | That participant's account on Averato Chain, `ak_…` (in the same list); part of the signed text |
| `hour` | The hour the energy was measured in: **whole hours since 1970-01-01 00:00 UTC**, i.e. `floor(unix_seconds_of_hour_start / 3600)`. For 23 Nov 2026 10:00–11:00 UTC: `498730` |
| `amount` | The energy in that hour, in **µkWh** (= mWh, = Wh × 1000), a non-negative integer |
| `signature` | The meter's signature of this reading (§3), hex, 64 bytes |

**Rules:**
- **One reading per meter per hour, final.** The Ledger accepts each (kind, participant, hour) **once** and refuses a second one. There are no corrections, so send an hour only when it is complete and final.
- **A missed hour** may be sent later, for example after an outage. Readings can arrive in any order.
- **Energy, not power:** the energy in that hour, from the meter's energy register (the difference of the cumulative register), never an estimate.
- **Time:** UTC, from a synchronised clock (NTP).

## 3. Signing

1. **The text,** exactly, in UTF-8, with no spaces or newline:
   ```
   AVER meter reading|<kind>|<account>|<hour>|<amount>|aver
   ```
2. **Its hash:** BLAKE2b with a 32-byte digest (blake2b-256), no key.
3. **The signature:** Ed25519 of that 32-byte hash, with the meter's private key. That gives 64 bytes, sent as hex.

**The meter's key:**
- **One Ed25519 key pair per meter,** generated on the meter or in TechUpgrade's gateway beside it, ideally in a secure element.
- **The private key never leaves it.** Averato never sees it.
- **Registration:** TechUpgrade gives Averato the **public key** (32 bytes, hex). Averato registers it in the Ledger as that meter's key (it appears as an `ak_…` address).
- **A replaced meter** gets a new key, registered the same way.

**Test vector.** The key below is for testing only; never use it. Ed25519 is deterministic, so your signature must be byte-identical:

| | |
|---|---|
| private key seed (32 bytes) | `0707070707070707070707070707070707070707070707070707070707070707` |
| meter public key as `ak_` | `ak_2nBeEMDjAzFa9Ev2pxwejYrgCRmSLx96SbA24uhdMMTUktJWvK` |
| account | `ak_9dbLUY1MvQ6qYp385eSuA8uAvwcqrzRs1cVXtM7c9XoVhvqzs` |
| hour | `498730` (2026-11-23 10:00 UTC) |
| amount | `1250000` (1.25 kWh) |
| text | `AVER meter reading\|consumption\|ak_9dbLUY1MvQ6qYp385eSuA8uAvwcqrzRs1cVXtM7c9XoVhvqzs\|498730\|1250000\|aver` |
| blake2b-256 (hex) | `5c87c382c155170088de575c220b49761096da93dfa079084b32042361155765` |
| signature (hex) | `14556134bf75b7964c17c76fb3af2d39d37928ad6bc3a9993ec03c8bbab5b812ca09d38f46157d064d3b3f9fb97dedbfa7d17aaf81a33f83a38aac5f15814403` |

(In the table the `|` separators are escaped as `\|`; the real text has plain `|`.)

## 4. Delivering readings

`POST {LEDGER_URL}/v1/meter-readings`, one reading per request.

**Headers:**
- `Authorization: Bearer <JWT>`: a Core token with the role `service.meters`, which Averato issues to TechUpgrade;
- `Idempotency-Key: <unique per reading, e.g. kind:participant:hour>`.

**Body:**
```json
{ "kind": "consumption", "participant_id": "…", "hour": 498730, "amount": 1250000,
  "signature": "14556134…4403" }
```

**Answers:**

| Status | Meaning | What to do |
|---|---|---|
| `200` | Accepted; on its way to the chain (`state`: `submitted` / `included` / `final`) | Done |
| `409 already_reported` | This (kind, participant, hour) was received before | Done; do not resend |
| `422 BAD_METER_SIGNATURE` | Not signed by this participant's registered meter key, or the text differs | Check the key and the text; alert |
| `422 NO_PRODUCTION_REPORTED` | A consumption hour arrived before its producer's production hour | Send again after the producer's hour |
| `422 OVER_CAPACITY` | Production above the plant's rated capacity for an hour | Check the meter; alert |
| `400 …` | A field is missing or malformed | Fix |
| `5xx`, `503 CHAIN_UNAVAILABLE` | Temporary | Retry with backoff, the same Idempotency-Key |

A refused reading (`400` or `422`) does **not** take its hour: the hour stays open for a correct reading (for example
after a meter key was replaced, or once the producer's hour is in). Only an accepted reading takes it; a second one
is then answered `409 already_reported`. (Until 20 Dec 2026 a refusal took the hour; changed so that nobody holding
the token can block an hour with badly signed readings.)

## 5. Questions for TechUpgrade

1. **Which meters can you monitor,** at producers and at consumers? In particular:
   - **vending machines:** do they measure their own energy?
   - **DGX nodes:** a metered PDU or smart plug?
2. **Where can the key live:** in the meter, or in your gateway beside it? Is a secure element available?
3. **Granularity:** can you deliver complete hourly energy (from the cumulative register) for every meter?
4. **Certification:** are the meters MID-certified, or which are?
5. **Timeline:** for a first pilot, one producer and one vending-machine operator.
