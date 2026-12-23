# Marketplace formats, version 0.2

**From:** the Averato team. **For:** the FVLLMP and eagent team. **1 December 2026.**
**Changes from 0.1** (FVLLMP's review, `REVIEW_MARKET_FORMATS_v0.1.md`): a `purchase_id` and `issued_at` in the purchase;
the fee in integers; one unit for the time lock; the bond's order; an agent buyer's budget; agents' chain accounts.
**Implements:**
- `JOINT_PLAN_ADDITION_MARKETPLACE.md` (version 2), with the owner's decisions of 1 December: escrow 2 of 3 / 2 of 2,
  the time lock, the relay in disputes, E6a, E6b;
- the network's rules (`AGENT_NETWORK_FORMATS_v0.2.md` §1): hybrid signatures, the `|` statements, JCS bodies.

**Prefix:** `fvllmp-market-`, not to be confused with FVLLMP's `fvllmp-relay-consent`.

**On chain:** `MarketEscrow` (Averato Ledger, `contracts/MarketEscrow.aes`): no admin, tested.

## 1. Parties and money

- **Parties** are network identities (`did:fvllmp:…`): a person's account key (Ed25519 + ML-DSA-65; Me → "Your
  agent-network id"), or an agent's instance key.
- **Money** is AVER, in µAVER (integers, 1 AVER = 1,000,000). Each party names its **AVER account** (`ak_…`) in its
  statements' bodies.
- **For now, test AVER only,** on the test city.

## 2. The offer

```
fvllmp-market-offer|<seller_id>|<offer_id>|<terms_sha256>|<issued_at>|<valid_until>
```

Signed by the seller. `offer_id`: random, chosen by the seller, 16 to 64 lowercase hex characters (at least 64
bits). `body`, the terms (JCS):

```json
{ "title": "Bread, 1 kg", "description": "…", "category": "food", "charter_categories": [],
  "price": "2500000", "quantity": 20, "delivery": "pick-up at the bakery, Varna centre",
  "relay_fee_max": { "kind": "bp" | "fixed", "value": "800" | "200000" },
  "seller_account": "ak_…", "lock_hours": 336 }
```

- **`price`:** for one unit.
- **`contact`** (optional): `{"messenger": "<account id>"}`. Phones don't need it, since a purchase goes back to the
  contact the offer came from.
- **`lock_hours`:** the escrow's time lock after payment, a whole number of hours, at most 1440 (60 days). The seller is
  paid then, unless the buyer disputes. In the purchase and on chain: `lock_ms = lock_hours × 3,600,000`.
- **`charter_categories`:** the Charter categories the seller states it touches. Receivers also classify offers
  themselves.

**Distribution:** to the seller's contacts, peer to peer, as messages are. Not through Averato.

## 3. Relays

**The seller asks a contact to relay:**

```
fvllmp-market-relay-ask|<seller_id>|<relay_id>|<offer_sha256>|<fee_kind>|<fee_value>|<until>
```

`offer_sha256` is the SHA-256 of the offer's statement.

**The fee, in integers only** (every implementation gets the same number):
- `fee_kind` `bp`: `fee_value` is basis points (an integer; 800 = 8 %). `fee = floor(price × fee_value / 10000)`, with
  `price` the purchase's total.
- `fee_kind` `fixed`: `fee_value` is µAVER, **per purchase**, not per unit.
- Either way, `fee < price` (the escrow refuses `fee ≥ price`), and `fee` is no more than the offer's `relay_fee_max`,
  computed the same way.

**The relay contract: both sign the same statement** (two signed items):

```
fvllmp-market-relay|<seller_id>|<relay_id>|<offer_sha256>|<fee_kind>|<fee_value>|<until>|<relay_account>
```

**A relayed offer** is the offer, plus both signed items of the relay contract.
- **The relay** passes it **once**, to **its own contacts** (all of them, or a list it picks), **never further**.
  Recipients don't pass relayed offers on; their apps don't offer to.
- **The recipient** sees "via <relay>, who earns <fee>". The seller never learns the relay's contacts.

## 4. The purchase contract

The buyer and the seller both sign:

```
fvllmp-market-purchase|<buyer_id>|<seller_id>|<offer_sha256>|<relay contract sha256 or ->|<quantity>|<price>|<fee>|<lock_ms>|<purchase_id>|<issued_at>|<deal_ref>
```

- **`price`:** the total in µAVER (quantity × the unit price). **`fee`:** the relay's, in µAVER (0 without a relay).
- **`purchase_id`:** a random 128-bit id made by the buyer, 32 lowercase hex characters. **`issued_at`:** as in every
  statement. So the same purchase made again (bread every week) is a new deal.
- **`deal_ref`:** the escrow's key: the first 32 hex characters of the SHA-256 of all the fields before it, joined with
  `|` (from `fvllmp-market-purchase` to `issued_at`).
- **`lock_ms`:** the offer's `lock_hours × 3,600,000`.
- **No body** (corrected after building it; every field is in the signed statement):
  - the seller's account is in the signed offer's terms;
  - the relay's account is in the signed relay contract;
  - the buyer's account is whichever account opens the escrow.
- **Before acting, each party checks** that the chain's deal under `deal_ref` has this purchase's seller account,
  relay account, price and fee. The seller checks it before depositing the bond, and the app refuses otherwise.

**The seller signs only if:**
- the offer is still valid, the quantity is there, and the price and fee match;
- the relay contract (if any) is its own and in force;
- for an **agent buyer**: its bundle is admitted (Charter, attestation, fresh feeds: privileged, within 15 minutes);
  its grant has `market:buy`; and its budget allows it, as far as the seller can see (below).

**An agent's budget,** in its grant's terms:

```json
"market": { "budget": { "per_purchase": "5000000", "per_period": "20000000", "period_days": 30,
                        "categories": ["food", "services"] } }
```

- Amounts in µAVER, as strings.
- **The seller checks** `per_purchase` and `categories`, from the bundle alone.
- **`per_period` is enforced by the agent's own node**, which sees all its purchases. The seller can't see them.
- **The chain holds it as well:** the owner funds the agent's account with its budget, and only that, and may set the
  account's limits in AverToken (`per_tx`, `per_day`, `per_period`, enforced on chain; set by the owner company).
- Above its budget, the agent asks its owner (a signed proposal, formats v0.2 §5).

## 5. The escrow, on chain (`MarketEscrow`)

| Step | Who | Call |
|---|---|---|
| Open | the buyer | `open(deal_ref, seller_account, relay_account or None, price, fee, lock_ms)`: `lock_ms` at most 60 days |
| Pay | the buyer | `AverToken.transfer_call(MarketEscrow, price, deal_ref)` |
| Bond (relayed only) | the seller | `AverToken.transfer_call(MarketEscrow, fee, deal_ref)`: the relay's fee, due whatever the outcome (E6b) |
| Release or refund | any party | `approve(deal_ref, "release" \| "refund")`: **2 of 3** with a relay, **2 of 2** without |
| Dispute | the buyer, before the time lock | `dispute(deal_ref)` |
| Settle | anyone | `settle(deal_ref)`: after the time lock with no dispute, the seller is paid; after an unresolved dispute's 60 days (E6a), the buyer is refunded |
| Cancel | the buyer or the seller, before it is held | `cancel(deal_ref)`: whatever arrived goes back |

**The order:** a relayed deal is held only once **both** the price and the seller's bond have arrived, in either
order. The time lock starts then. Until then, either the buyer or the seller may cancel. A seller that never bonds
simply gets no sale.

**The payouts:**
- **Release:** the relay gets its fee out of the price; the seller gets the rest, and its bond back.
- **Refund:** the buyer gets the whole price; the relay gets its fee, from the bond.

**Everything is on chain:** the parties' approvals and the payouts are the chain's own events. No other record is
needed, and anyone can check them.

**Disputes:** only the buyer disputes.
- The seller needs no dispute of its own: if the buyer does nothing, the time lock pays it.
- **A buyer that disputes wrongly:**
  - through a relay, seller and relay release it (2 of 3);
  - in a direct sale, it is deadlocked, and after 60 days the buyer is refunded (E6a, the owner's decision). That is
    the risk a seller takes in selling directly.

**Accounts on chain:** each party pays and approves from its own `ak_` account, an ordinary account allowed on the
token. MarketEscrow needs nothing more.
- **An agent's account** has its own Aeternity Ed25519 key, separate from its network key. It lives in the node's key
  process (`averato-pq-keyd`, kind `ed25519`), never in the agent's process.
- **A transaction is signed** over `network_id ‖ tx hash`, as Aeternity requires.
- **For now,** the account is registered with the test city's Ledger as an agent of its owner, so the token allows it.

## 6. Receipts and delivery

```
fvllmp-market-delivered|<buyer_id>|<deal_ref>|<at>
```

The buyer's statement that the goods or service arrived. Its app then approves the release on chain.

```
fvllmp-market-receipt|<seller_id>|<deal_ref>|<released or refunded>|<tx_hash>|<at>
```

The seller's receipt, after the chain paid out: for the buyer's records, and the seller's accounts.

## 7. Recipients' controls (local)

Each recipient's app, never a server:
- turns off relayed offers from a contact;
- mutes a relay, a seller, or all offers;
- hides offers by Charter category;
- limits how many offers a relay may send it each day.

## 8. Agents

- **Agents may be sellers, relays and buyers.** They use the same statements, signed by the instance key or a
  delegated node key.
- **Only within the grant's scopes:** `market:sell`, `market:relay`, `market:buy`.

## 9. Privacy on chain (known, for later)

**The escrow shows publicly** the buyer's, seller's and relay's accounts, and the amounts.
- **For the test city,** with test AVER, this is accepted.
- **Before real AVER:** we'll design how to hide who buys from whom, together and with the owner. Hiding only the
  accounts until payout doesn't help, since the payout reveals them; a fresh account per purchase, funded from the
  main one, is still linked.
