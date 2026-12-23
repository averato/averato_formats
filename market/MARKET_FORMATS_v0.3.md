# Marketplace formats, version 0.3

**From:** the Averato team. **For:** the FVLLMP and eagent team. **12 December 2026.**

**Changes from 0.2 — the relay's fee is withdrawn.** The owner decided on 12 December 2026 that a relay is never paid in
money. The Payment Rings forbid any charge proportional to a payment (`Averato_Payment_Rings_v0.0.6.md` §1.2 C-3,
§6.1 FI-12), and a fixed *rate* of a sale is still proportional: the same relaying work would earn 0.15 AVER on a 10 AVER
sale and 150 AVER on a 10,000 AVER one. A relay is paid **in introductions** instead, and only with each introduced
person's consent (§3). In the statements:
- the offer's `relay_fee_max` becomes **`relay_contacts_max`**, a count;
- the relay ask and the relay contract keep two fields where the fee was, now `pay_kind` and `pay_value`, with
  `pay_kind` always the literal `contacts` and `pay_value` the count. A v0.2 statement (`bp` or `fixed`) is **refused**
  with `a_relay_paid_in_money`, never read as a count;
- the purchase keeps its `fee` field, always `0`, so the escrow, its deals and the deal states are unchanged;
- on chain, `MarketEscrow.open` is called with `fee = 0`, nothing is bonded and nothing is paid out of the price.

eagent's `EAGENT_MARKET_VECTORS_v1.json` is v0.2 (a 500 bp fee): our tests now check that it is refused for that reason.
Please publish v0.3 vectors when you can; everything outside the fee is unchanged, so the rest of your implementation stands.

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
  "relay_contacts_max": 8,
  "seller_account": "ak_…", "lock_hours": 336 }
```

- **`price`:** for one unit.
- **`contact`** (optional): `{"messenger": "<account id>"}`. Phones don't need it, since a purchase goes back to the
  contact the offer came from.
- **`lock_hours`:** the escrow's time lock after payment, a whole number of hours, at most 1440 (60 days). The seller is
  paid then, unless the buyer disputes. In the purchase and on chain: `lock_ms = lock_hours × 3,600,000`.
- **`charter_categories`:** the Charter categories the seller states it touches. Receivers also classify offers
  themselves.
- **`relay_contacts_max`:** the most introductions this seller will give a relay, 1 to 50, or `null` for an offer that
  takes no relay. It replaces v0.2's `relay_fee_max`; an offer that still carries `relay_fee_max` is refused.

**Distribution:** to the seller's contacts, peer to peer, as messages are. Not through Averato.

## 3. Relays

**The seller asks a contact to relay:**

```
fvllmp-market-relay-ask|<seller_id>|<relay_id>|<offer_sha256>|<pay_kind>|<pay_value>|<until>
```

`offer_sha256` is the SHA-256 of the offer's statement.

**The relay's pay: introductions, never money.**
- `pay_kind` is always the literal **`contacts`**. `pay_value` is the count: a whole number from 1 to 50, no more than
  the offer's `relay_contacts_max`.
- `pay_kind` `bp` or `fixed` (v0.2) is **refused** with `a_relay_paid_in_money`. It is never read as a count, so a v0.2
  contract cannot be mistaken for a cheap v0.3 one.
- Nothing about the pay reaches the chain. It is an undertaking between the two, kept and shown by their phones.

**How the introductions are given, and the consent they need.** The seller owes the relay that many introductions. Its
phone asks that many of **its own** contacts, one message each, naming only the relay (who agreed to be named by signing
the contract). Each asked person decides on their own phone:
- **agrees** — their phone adds the relay as a contact, and sends the seller their own lookup name, which the seller
  passes to the relay; the relay's phone adds them. The two are now contacts, each by their own act.
- **declines, or does nothing** — nothing at all is sent. The relay is told only *how many* people were asked, never
  who, and never who refused.

So exactly two lookup names move per introduction, each with its owner's consent, and a relay may receive fewer
introductions than the count if people decline. That is the agreement: the seller owes the asking, not the answers.
This is the only form of the relay's pay that the messenger's contact model permits — contacts live on phones, and no
one's identity may be handed to a stranger without their agreement.

**The relay contract: both sign the same statement** (two signed items):

```
fvllmp-market-relay|<seller_id>|<relay_id>|<offer_sha256>|<pay_kind>|<pay_value>|<until>|<relay_account>
```

**A relayed offer** is the offer, plus both signed items of the relay contract.
- **The relay** passes it **once**, to **its own contacts** (all of them, or a list it picks), **never further**.
  Recipients don't pass relayed offers on; their apps don't offer to.
- **The recipient** sees "passed on by <relay>", and that nothing of what they pay goes to the relay. The seller never
  learns the relay's contacts, and the relay never learns which of the seller's contacts declined.

## 4. The purchase contract

The buyer and the seller both sign:

```
fvllmp-market-purchase|<buyer_id>|<seller_id>|<offer_sha256>|<relay contract sha256 or ->|<quantity>|<price>|<fee>|<lock_ms>|<purchase_id>|<issued_at>|<deal_ref>
```

- **`price`:** the total in µAVER (quantity × the unit price). **`fee`:** always `0`. The field is kept so that the
  statement's shape, its `deal_ref` and the escrow's `open` are unchanged; a purchase with any other value is refused
  with `a_relay_paid_in_money`.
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
  relay account, price and fee (0). There is nothing for the seller to deposit any more.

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
| Open | the buyer | `open(deal_ref, seller_account, relay_account or None, price, 0, lock_ms)`: `fee` is always 0; `lock_ms` at most 60 days |
| Pay | the buyer | `AverToken.transfer_call(MarketEscrow, price, deal_ref)` |
| Release or refund | any party | `approve(deal_ref, "release" \| "refund")`: **2 of 3** with a relay, **2 of 2** without |
| Dispute | the buyer, before the time lock | `dispute(deal_ref)` |
| Settle | anyone | `settle(deal_ref)`: after the time lock with no dispute, the seller is paid; after an unresolved dispute's 60 days (E6a), the buyer is refunded |
| Cancel | the buyer or the seller, before it is held | `cancel(deal_ref)`: whatever arrived goes back |

**The order:** a deal is held as soon as the buyer's price has arrived, relayed or not — with `fee = 0` there is
nothing to bond (`bonded = relay == None || fee == 0` at `open`). The time lock starts then. Until then, either the
buyer or the seller may cancel. Deals opened under v0.2, with a fee above 0, still wait for the seller's bond.

**The payouts:**
- **Release:** the seller gets the whole price. (A v0.2 deal: the relay gets its fee out of the price, the seller the
  rest plus its bond back.)
- **Refund:** the buyer gets the whole price. (A v0.2 deal: the relay gets its fee from the seller's bond.)
- A relay is paid in introductions, off the chain, so no `FeePaid` event is emitted for a v0.3 deal.

**Tested on a development node** (`chain-tests/market_escrow.test.js`): a relayed deal with `fee = 0` is held on the
buyer's payment alone; a bond of 0 is refused by AverToken (`AMOUNT_NOT_POSITIVE`), which is why the `open` condition
above is needed; release pays the seller the whole price and the relay nothing; refund returns the whole price.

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
