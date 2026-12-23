# Marketplace formats, version 0.1 (for review)

**From:** the Averato team. **For:** the FVLLMP and eagent team. **1 December 2026.**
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

Signed by the seller. `body`, the terms (JCS):

```json
{ "title": "Bread, 1 kg", "description": "…", "category": "food", "charter_categories": [],
  "price": "2500000", "quantity": 20, "delivery": "pick-up at the bakery, Varna centre",
  "relay_fee_max": { "kind": "percent" | "fixed", "value": "8" | "200000" },
  "seller_account": "ak_…", "lock_hours": 336 }
```

- **`price`:** for one unit.
- **`lock_hours`:** the escrow's time lock after payment. The seller is paid then, unless the buyer disputes.
- **`charter_categories`:** the Charter categories the seller states it touches. Receivers also classify offers
  themselves.

**Distribution:** to the seller's contacts, peer to peer, as messages are. Not through Averato.

## 3. Relays

**The seller asks a contact to relay:**

```
fvllmp-market-relay-ask|<seller_id>|<relay_id>|<offer_sha256>|<fee_kind>|<fee_value>|<until>
```

`offer_sha256` is the SHA-256 of the offer's statement; `fee_kind` is `percent` or `fixed`.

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
fvllmp-market-purchase|<buyer_id>|<seller_id>|<offer_sha256>|<relay contract sha256 or ->|<quantity>|<price>|<fee>|<lock_ms>|<deal_ref>
```

- **`price`:** the total in µAVER (quantity × the unit price). **`fee`:** the relay's, in µAVER (0 without a relay).
- **`deal_ref`:** the escrow's key: the first 32 hex characters of the SHA-256 of the statement's first nine fields.
- **`body`** (JCS): `{"buyer_account": "ak_…", "seller_account": "ak_…", "relay_account": "ak_…" | null, "note": "…"}`.

**The seller signs only if:**
- the offer is still valid, the quantity is there, and the price and fee match;
- the relay contract (if any) is its own and in force;
- for an **agent buyer**, its bundle's grant has `market:buy`, and the budget (`per_purchase`, `per_period`,
  `categories`) allows it.

## 5. The escrow, on chain (`MarketEscrow`)

| Step | Who | Call |
|---|---|---|
| Open | the buyer | `open(deal_ref, seller_account, relay_account or None, price, fee, lock_ms)` |
| Pay | the buyer | `AverToken.transfer_call(MarketEscrow, price, deal_ref)` |
| Bond (relayed only) | the seller | `AverToken.transfer_call(MarketEscrow, fee, deal_ref)`: the relay's fee, due whatever the outcome (E6b) |
| Release or refund | any party | `approve(deal_ref, "release" \| "refund")`: **2 of 3** with a relay, **2 of 2** without |
| Dispute | the buyer, before the time lock | `dispute(deal_ref)` |
| Settle | anyone | `settle(deal_ref)`: after the time lock with no dispute, the seller is paid; after an unresolved dispute's 60 days (E6a), the buyer is refunded |
| Cancel | the buyer or the seller, before it is held | `cancel(deal_ref)`: whatever arrived goes back |

**The payouts:**
- **Release:** the relay gets its fee out of the price; the seller gets the rest, and its bond back.
- **Refund:** the buyer gets the whole price; the relay gets its fee, from the bond.

**Everything is on chain:** the parties' approvals and the payouts are the chain's own events. No other record is
needed, and anyone can check them.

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

## 8. For your review

1. **Agents as sellers, relays and buyers:** the same statements, signed by the instance key (or a delegated node
   key).
2. **The `deal_ref` derivation** (§4).
3. **What a seller's app checks** before signing a purchase (§4), especially an agent buyer's budget.
