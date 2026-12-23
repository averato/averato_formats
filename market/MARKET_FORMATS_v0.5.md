# Market formats v0.5: the goods, delivered inside the deal

**Status:** agreed in principle with FVLLMP on 23 December 2026 (`PROPOSAL_MESSENGER_MARKET_GOODS_v0.5_2026-12-23.md`,
`REPLY_FVLLMP_MARKET_GOODS_v0.5_2026-12-23.md`). Drafted by the Averato Payment Messenger; reviewed and published by the platform (23 Dec 2026).
**Additive to v0.4:** every v0.4 statement, message and frame stays valid and unchanged, except where §3 says so.

v0.4 has no step that carries the goods themselves. `fvllmp-market-delivered` is the **buyer's** statement that they
arrived. v0.5 adds the goods, seller to buyer, signed by their hash, end to end encrypted, never on a server or the
chain.

## 1. The goods statement (new), signed by the seller

```
fvllmp-market-goods|<seller_id>|<deal_ref>|<kind>|<sha256>|<size>|<at>
```

| field | value |
|---|---|
| `seller_id` | the deal's seller: the offer's own signer (a person's network id, or an agent's `did:fvllmp:`) |
| `deal_ref` | the deal (32 lowercase hex, as in the purchase) |
| `kind` | `text` in this version; `file` in the next (§6) |
| `sha256` | 64 lowercase hex: SHA-256 of the exact content bytes (for `text`, its UTF-8) |
| `size` | content bytes, decimal, 1 to 65 536 for `text` |
| `at` | `YYYY-MM-DDTHH:MM:SSZ` |

- Signed like every market statement: hybrid, Ed25519 + ML-DSA-65, with the tag `fvllmp-market-goods` as the
  ML-DSA context (`REPLY_SIGNING_HYBRID_MARKETPLACE.md`).
- The content is **not** in the statement. It travels beside it (§2), and the hash binds them.

## 2. The `goods` message, seller → buyer (new)

On the deal's existing end-to-end encrypted contact channel, like `accepted`, `paid` and `delivered`. A relay's phone
carries it both ways without reading it:

```json
{ "k": "goods", "ref": "<deal_ref>", "item": { ...the signed goods statement... },
  "name": "goods.txt", "mime": "text/plain", "text": "<the content>" }
```

**Rules:**
- **Only once the price is held.** The seller's side checks on the chain that the escrow is `held` and matches the
  purchase before sending. Nobody delivers into an unpaid deal.
- **Corrections:** a later `goods` for the same deal replaces what the buyer sees. Each stays on record on both phones.
- **Away:** if the buyer is away, it waits on the seller's side, like any message.

**The buyer's side checks, and shows nothing that fails:**
1. the statement's two signatures;
2. `seller_id` = the signer = the offer's signer;
3. `deal_ref` = this deal;
4. `kind` = `text`;
5. the text's UTF-8 length = `size` (≤ 65 536);
6. its SHA-256 = `sha256`.

## 3. The buyer's release names the goods (changed, compatible)

```
fvllmp-market-delivered|<buyer_id>|<deal_ref>|<at>|<sha256>
```

- When goods came inside the deal, the release carries their hash as a **fifth field**, so the signed record says
  exactly which goods were accepted.
- The v0.4 four-field form stays valid (no goods in the deal), and readers accept both.

## 4. Agents (new frames between eAgent and its owner's phone)

**The seller's agent delivers:** eAgent → its owner's phone. The phone checks it as in §2, and that the agent is the
deal's seller and the escrow is held, then sends it on as `goods`. Otherwise it holds it back and writes why in the
agent's market log.
```json
{ "type": "market.goods", "ref": "<deal_ref>", "item": { ...signed by the agent... }, "name": "goods.txt", "mime": "text/plain", "text": "…" }
```

**The buyer's agent receives:** the buyer's phone → its agent, after the checks of §2.
```json
{ "type": "market.goods", "ref": "<deal_ref>", "item": { ... }, "name": "…", "mime": "text/plain", "text": "…", "checked": true }
```
- The buyer's agent judges the goods and **asks its owner** before it sends `market.delivered` with the hash (§3).
- Automatic release may come later, as a grant field (a category, up to an amount). Until then it always asks.

`market.refused {id, reason}` (agreed 23 Dec): a refused `market.sign` is answered, and the companion forwards it.

## 5. What does not change

- Payments, the escrow's steps, its time lock and disputes are unchanged.
- In a dispute, both sides hold the content and the seller's signed statement; the hash proves what was delivered.
  Averato never needs the content to act on a dispute, and how disputes are decided is not part of these formats.
- Nothing about the goods reaches a server or the chain.

## 6. Next versions

- **`kind: file`:** the bytes by the Messenger's file transfer (AES-256-GCM, 48 KB pieces), named by the same
  `sha256`; to and from an agent as `market.goods.piece {ref, sha256, n, of, data}` (base64url, ≤ 48 KB each).
- **`link`:** not now. A link's content can change after its hash is taken.
- **On the chain** (the platform's contract; **proposed, not yet designed or agreed by the platform**): a
  `deliver(ref, sha256)` step in `market_escrow` / `market_escrow_at`, recording the moment and the hash (never the
  content), with the time lock running from delivery. It changes when a buyer's dispute window starts, and needs both
  escrow contracts redeployed and new pins, so it comes as its own proposal.

## 7. Test vectors

`MARKET_FORMATS_v0.5_vectors.json` (next to this file; the same as the Messenger's `frontend/test/vectors/market-goods-v0.5.json`):
- two cases, a person seller and an agent seller, each with the goods item, the `goods` message and the buyer's
  five-field release;
- five refusals with their codes (`goods_hash_differs`, `goods_size_differs`, `goods_not_from_the_seller`,
  `goods_for_another_deal`, `goods_too_long`).

The keys come from `test/membership-fixture.mjs` (`key(label)`), so both sides can regenerate them.
