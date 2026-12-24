# Averato system implementation and conformance matrix

*Draft v0.1, 24 Dec 2026.* For each economic operation of the Averato payment system: the rule, where each layer
implements it, and **which test proves it there**. The aim: the simulator, the contracts and the Ledger apply the
same rule, and the Messenger explains the actual result instead of calculating a version of its own.

**How a row is verified:** every cell names a file and a function or test that was read, not remembered. A row is
*verified* when every layer that takes part has both the rule in its code and a test of it. Otherwise each gap is
named. Rows not yet worked through say so.

| Layer | Repository | Evidence looked for |
|---|---|---|
| Economic specification | averato_payment_rings (`specification/`) | the rule, its invariants |
| Simulator | averato_payment_rings (`arsim/`) | the transition (TR-…) and its test |
| Formats | averato_formats | the message or signed statement |
| Cryptography | averato_pq | the signature that is checked |
| Contracts | averato_contracts | the on-chain rule and its test |
| Gateway | averato_gateway | the call that carries it |
| Ledger | averato_ledger | its accounting and status, and its test |
| Messenger | averato_payment_messenger | what the person is shown, and its test |

## Summary

| # | Operation | State |
|---|---|---|
| 1 | Household electricity: delivery, AVER issuance, debt and the C8 protection | **verified** (the rule holds everywhere); 4 findings on wording and tests (2 fixed) |
| 2 | Settling an electricity debt (AVER destroyed) | divergence found and **fixed on the test network** (24 Dec): the contract now pays the oldest debt first; live waits for the owner's go |
| 3 | A payment between two participants (no fee) | **verified**, no findings |
| 4 | Interest-free credit: the essential line of a household, a firm's credit line | **2 divergences, fixed on the test network** (24 Dec); 2 model differences noted |
| 5 | Agents (AVERa): bridging in within the principal's ceiling, the agent's limits, bringing back | **1 divergence (simulator) and 2 gaps, fixed**; 2 model differences noted |
| 6 | A market deal in escrow: open, pay, approve, release, dispute, the time lock | **verified** after a fix: money relay fees (against OD-5) were refused by the Messenger only; now refused by the Ledger and the contract too (test network; the live chain on its next escrow replacement) |
| 7 | Offline purse: notes signed, redeemed once | **verified**; 2 gaps (the suggested size; a recovery does not move the purse's wallet) |
| 8 | Bulk payments and payroll: all or none | **verified**; 1 model difference |
| 9 | Buying AVER from a licensed producer and selling it back | **verified** (contract, Ledger); 1 model difference, 1 wording issue in the specification, no Messenger test |
| 10 | AVERi: issuance against euros paid, retirement for shares | **two different designs**: the built AVERi (a payment step to legal shares) is not the simulator's (capacity shares); owner to decide |
| 11 | Account recovery by trusted contacts | **verified**; 2 gaps (a refused finishing step was silent, now logged; the purse's wallet, row 7) |
| 12 | A ring's vote and its anchor | **verified**; consequences of not voting left for later, as designed |

## 1. Household electricity and the C8 protection

**The rule (owner's decision C8, 12–13 Dec 2026):** a household is never cut off. When it has debt from an earlier
billing cycle, it is *restricted*: no new credit and no bridging to its agents. But its supply continues, its
consumption is still counted, the matched energy still creates AVER for the producer, and its debt grows. A
**company** with such debt is *blocked*: its new consumption is refused, and its producer may stop supplying it.

| Layer | Where | Test |
|---|---|---|
| Specification | Payment Rings; Ledger spec §5.3 ("Unsettled debt restricts; it stops supply only for companies") | — |
| Simulator | `arsim/apps/ars_kernel/src/ars_tr.erl` TR-029 (`c8 => true`: a blocked household stays supplied, issuance and debt continue) | `ars_tr_tests:c8_household_never_cut_off_test` |
| Formats | `meter/AVER_METER_READINGS.md` (the signed hourly reading) | the format's vectors |
| Cryptography | the meter's signature, checked in the contract (`signed(k.meter, "consumption", …)`) | contract tests |
| Contracts | `EnergyMint.aes`: `report_consumption` (`require(household(c) \|\| !overdue(…))`, then `mint_energy`), `blocked` (never for a household), `restricted` (for everyone), `bridge_in` (refused while restricted) | `energy_mint.test.js`: "A household with debt from an earlier cycle keeps its electricity: restricted, never blocked (C8)" |
| Gateway | carries the reading and reads `blocked`/`restricted` (`src/chain.mjs`) | — (passes through) |
| Ledger | `al_producer.erl`: the bill's status from the chain's `blocked` and `restricted` (blocked never shown for a household) | `al_SUITE`: a company with overdue debt is `blocked` (line ~623); a person consumer is a household by default (line ~673) |
| Messenger | `frontend/src/lib/ringsfmt.js` (C8 wording) | `frontend/test/rings.test.js` |

**Verified:** the simulator and the contract implement the same rule, and both have a test of it. The Ledger takes
the status from the contract, so it cannot disagree with it.

**Findings:**
1. **Misleading wording in two comments.** `EnergyMint.aes` says a restricted consumer gets "no new credit or
   issuance", and `al_producer.erl` says "no new credit or AVER from its use". For a household both are wrong: its
   consumption still creates AVER (for the producer), as the code and the simulator do. Correct wording: *"no new
   credit and no bridging; a company's new consumption is also refused, a household's is not."* (An outside review
   of the documentation repeated the misleading phrase, so it matters.)
2. **A missing Ledger test.** No Ledger test asserted the C8 outcome itself: that a *household* with debt from an
   earlier cycle is reported as `restricted`, not `blocked`, and that its new readings are still accepted. The
   contract test covers it on the chain; the Ledger should cover what it shows.
3. **One word, two meanings in the API.** In the rings bill a person reads (`GET /v1/energy/bill`, `al_rings`),
   a *restricted* household is returned as `status: "blocked"`, `blocked: true` (with `supply_stop: false`); in the
   producer desk (`al_producer`), `blocked` means the supply may be stopped. The Messenger reads it correctly, but a
   household's own bill saying "blocked" invites mistakes. Renaming would break the Messenger, so it is documented in
   `al_rings` for now; a later API version should say `restricted` there.
4. **Wrong text in the Messenger** (`ElectricityView.jsx`): "No new credit or issuance until it is settled" and
   "New credit and new AVER from your own production wait until it is settled". The contract holds back new credit
   and bridging to agents only; `report_production` does not check the producer's debt, so a person's own production
   is not held back. Sent to the Messenger's maintainers with a suggested wording.

**Fixed (24 Dec 2026):** finding 1, the comments in `EnergyMint.aes`, `al_producer.erl` and `al_rings.erl`; finding
2, a new check in `al_SUITE` (a household with debt from an earlier cycle: `restricted`, `blocked: false`,
`supply_stop: false`, and a new reading still accepted).

## 2. Settling an electricity debt

**The rule:** a consumer pays back the energy it received by destroying that much of its own AVER, signed by itself,
never more than it owes, with no fee. Debt is due by the end of its own billing cycle; once no debt from an earlier
cycle is left, the consumer is no longer restricted (and a company no longer blocked).

| Layer | Where | Test |
|---|---|---|
| Specification | Ledger spec §5.3 ("Debt is due by the end of its cycle"); Payment Rings TR-030 | — |
| Simulator | `ars_tr.erl` TR-030 ExtinguishDeliveryDebt: `X ≤` the delivery debt; burns; reduces the **oldest** debt first; `unblock_if_clear` lifts the restriction once no non-performing debt is left | `ars_tr_tests` |
| Contracts | `EnergyMint.aes` `settle` (`amount ≤ debt`, `settle_burn` from the consumer's own account); `settle_with_credit`; `autosettle` | `energy_mint.test.js`: "Settling destroys the consumer's AVER…", "A company consumer settles only with its own wallet…", "Interest-free credit lines…", "Automatic settlement (P-2)…" |
| Gateway | `src/chain.mjs` `settle` (prepares the consumer's signed call) | gateway tests |
| Ledger | `POST /v1/settlements`, `/v1/energy/autosettle`; the bill in `al_producer.erl` (`overdue`, `this_cycle`, `due`) | `al_SUITE`: `consumer_settles`, the household settling from its essential line, automatic settlement |
| Messenger | the bill and the settlement result (`frontend/src/lib/ringsfmt.js`) | `rings.test.js`: "a settlement answers with what it really did…"; `txcheck.test.js`: "a settlement must do what the Ledger said it would…" |

**Divergence:**
1. **The contract keeps a consumer restricted until its whole debt is paid.** `EnergyMint` stores one debt total and
   `debt_cycle`, the cycle of the first delivery since the debt was last zero, and a partial settlement never moves
   `debt_cycle` forward (`overdue = debt > 0 && now_cycle > debt_cycle`). So a consumer that pays off all its debt
   from earlier cycles but owes anything from the current cycle **stays restricted** (a company stays **blocked**)
   until its debt is zero. The simulator settles the oldest debt first and lifts the restriction once no overdue debt
   is left, which is what the specification says.
2. **The Ledger shows the contradiction.** It computes `overdue` the simulator's way (the total debt minus what was
   delivered this cycle), but takes `restricted` from the contract. In the case above a person's bill would read
   "restricted" with "overdue: 0" and a `due` date already past.

**Fixed on the test network (24 Dec 2026):** `EnergyMint` keeps the latest cycle's debt apart (`last_cycle`,
`last_cycle_debt`), pays the older part first, moves `debt_cycle` forward once it is paid, and gives the Ledger
`overdue_of`; the gateway passes it on, and the Ledger shows it. Tested: a new contract test ("Paying the debt from
earlier cycles lifts the restriction, while this cycle's debt stays open"); all 55 contract, 17 gateway and 47
Ledger tests pass. On the test network the contract was replaced with its state carried over (3 producers, 32
consumers, the operator; supply = minted − settled), and reconciliation found no differences. **Live waits for the
owner's go** (a multisig replacement, as on 20 Dec 2026).

**Originally to decide (owner):** the fix belongs in the contract: keep the current cycle's part apart (for example
`debt_now` beside `debt`), settle the older part first, and move `debt_cycle` to the current cycle once the older part
is paid. That changes `EnergyMint`, which runs on the live chain, so it needs a replacement of the contract with its
state carried over (as on 20 Dec 2026), on the test network first. Until then, the Ledger could at least compute
`overdue` and `due` from the contract's own rule, so that what a person sees matches what the chain enforces.

## 3. A payment between two participants (no fee)

**The rule:** a payment moves exactly the amount from the payer to the payee. Nobody takes a fee, the supply does not
change, and the network fee is paid by Averato's fee sponsor in the chain's own coin, never in AVER.

| Layer | Where | Test |
|---|---|---|
| Specification | Payment Rings (no fees, FI-01, FI-12); Ledger spec R3 (allowlisted accounts) | — |
| Simulator | `ars_tr.erl` TR-007 TransferCT / TR-041 TransferAT (`transfer/4`: one debit, one credit) | `ars_props_tests`: FI-01/FI-12, no transition ever posts a fee |
| Contracts | `AverToken.aes` `transfer`: allowlisted sender and recipient, not to itself, within balance and limits; the payee is credited exactly `amount` | `aver_token.test.js` "R3: only allowlisted accounts send or receive": exact balances on both sides, the supply unchanged |
| Gateway | `src/chain.mjs`: prepares the payer's signed call; the fee sponsor tops up the network coin (`ensureFunded`) | gateway tests |
| Ledger | `POST /v1/transfers` → the operation and its journal entries, booked at finality | `al_SUITE`: exact available balances of payer and payee after the transfer |
| Messenger | the payment screen; every prepared transaction is read back before signing | `txcheck.test.js`: "every prepared transaction is read back: contract, function, arguments", "the signature is bound to the transaction…" |

**Verified:** every layer moves exactly the amount, and each has a test that shows it.

## 4. Interest-free credit

**The rule:** a line has a kind and a limit, set by Averato (the admin, or the operator up to its cap). A **firm**
draws AVER on its line and repays it; drawing creates the AVER and the same debt, repaying destroys it. A
**household**'s **essential** line is used only to settle electricity (C4). No interest: the debt changes only by
draws and repayments. **No new credit while the borrower is restricted** (debt from an earlier cycle, C8), and a
limit is **never cut below what is drawn** (Payment Rings §8, crisis rule: limits fall only gradually, by a
published schedule).

| Layer | Where | Test |
|---|---|---|
| Specification | Payment Rings v0.0.6 C4, C8, §8 (crisis rule); Ledger spec §5.3 ("no new credit … until it settles") | — |
| Simulator | `ars_tr.erl` TR-033 OpenCreditLine (`limit_below_drawn` refused), TR-034 DrawCredit (`member_blocked` refused; within the limit; creates the AVER and the debt), TR-035 RepayCredit (≤ owed; destroys), TR-036 ClassifyDebt | `ars_tr_tests`, `ars_props_tests` (no debt grows with time, FI-02/FI-03) |
| Contracts | `EnergyMint.aes` `set_line` (kinds; essential only for a household; operator cap), `draw` (firm lines only, within the limit), `repay`, `settle_with_credit` (the essential line, only for electricity) | `energy_mint.test.js`: "Interest-free credit lines: …; supply == debts + drawn", and (new) "No new credit while restricted, and a limit never below what is drawn" |
| Gateway | `src/chain.mjs`: the line read with the account; draw, repay, settle with credit | gateway tests |
| Ledger | `POST /v1/credit/lines`, `/v1/credit/draw`, `/v1/credit/repay`, `GET /v1/credit/line`, `/v1/credit/essential` (`al_operation.erl` `credit_op`) | `al_SUITE` `interest_free_credit_lines` |
| Messenger | the credit line and the electricity screens; the words of a credit call | `txcheck.test.js` "the words for the credit line read from the transaction" |

**Divergences (fixed on the test network, 24 Dec 2026):**
1. **New credit while restricted.** The specifications, the contract's and the Ledger's comments and the Messenger all
   say "no new credit until it is settled", and the simulator refuses a draw from a blocked member. But neither
   `EnergyMint.draw` nor the Ledger's `credit_draw` checked it, and no test covered it. **Fixed:** `draw` requires
   `!restricted(c)` (`BLOCKED_UNSETTLED_DEBT`).
2. **A limit below what is drawn.** The simulator refuses it and the crisis rule forbids it, but `set_line` allowed
   it. **Fixed:** `set_line` requires `limit >= drawn` (`BELOW_DRAWN`).

**Model differences (not bugs; recorded so they are known):**
3. **Classified credit debt.** In the simulator a credit debt can become delinquent or bad (TR-036), which blocks the
   member, also from electricity for a company. The contract has no classification: credit debt never restricts. The
   gradual, published schedule of the crisis rule is not built either. Both are designed in the specification only.
4. **The essential line** is a kind of line in the contract (only for households, only for electricity); the
   simulator's kernel has one kind of credit line, and models essential cover in its economy (`ars_econ`).

## 5. Agents (AVERa)

**The rule:** a principal (a person or a company) sets a ceiling over all its agents and moves AVER to them as AVERa
(bridging in: its AVER is destroyed, the agent's AVERa created), within that ceiling, **never while it is restricted**
(C8), and never taking what it needs for electricity (essential first, S-10). An agent pays within the limits its
principal sets (per transfer, per day, in all), only to holders allowed to hold AVERa. AVERa comes back as AVER
(bringing back), signed by the holder: an agent's goes to its principal, a provider's or seller's to itself.

| Layer | Where | Test |
|---|---|---|
| Specification | Payment Rings v0.0.6 (Agent Ring, AT-3), C8, S-10; `docs/AGENT_RING.md` | — |
| Simulator | `ars_tr.erl` TR-039 SetPrincipalCeiling, TR-040 BridgeIn (within the ceiling; **now** refused for a restricted principal), TR-041 TransferAT, TR-042 BridgeOut | `ars_tr_tests:agent_bridge_and_provider_loop_test` (with the new restricted case) |
| Contracts | `EnergyMint.aes` `set_ceiling`, `bridge_in` (`NOT_YOUR_AGENT`, `BLOCKED_UNSETTLED_DEBT`, `CEILING_EXCEEDED`), `bridge_out`; `AgentToken.aes` `transfer` within limits, `burn` only signed by the holder (`may_bring_back`) | `energy_mint.test.js` "The Agent Ring: …" (with the new restricted case); `agent_x402.test.js` |
| Gateway | `src/chain.mjs`: ceilings, top-ups, bringing back, the agent ring reads | gateway tests |
| Ledger | `al_agents.erl`: `/v1/agents/mine` (ceiling, room, `topup_headroom`, `topup_reason`), top-up and bring-back operations, essential first | `al_SUITE` `the_agent_ring`, `a_persons_agent_with_its_own_key` |
| Messenger | the agents screen (`AgentsView.jsx`), `ringsfmt.js` top-up reasons | `txcheck.test.js` "an agent's operation is bound by its bytes…" |

**Divergence (fixed, 24 Dec 2026):**
1. **The simulator let a restricted principal bridge in.** Its own C8 comment says "only new credit and the bridge
   stay closed to it (as the Ledger's EnergyMint does)", but TR-040 did not check it. **Fixed:** TR-040 returns
   `principal_blocked`; a test covers it. The published historical-crisis runs were rechecked after the change: the
   shortest crisis reproduces exactly in both economies; the full rerun of all ten is running.

**Gaps (fixed, 24 Dec 2026):**
2. **No contract test** showed that a restricted principal is refused (`BLOCKED_UNSETTLED_DEBT`); one is added.
3. **The Ledger showed room to top up that the chain would refuse:** `topup_headroom` ignored the restriction. It is
   now 0 with `topup_reason: "restricted"` (the Messenger is asked to give it words).

**Model differences:**
4. **Essential first (S-10)** is the Ledger's rule (`al_agents` caps a top-up at what is above the essential cover);
   neither the contract nor the simulator's TR-040 applies it.
5. **Who may hold AVERa:** the contract lets any holder the registrar allows (providers, producers, sellers in the
   market) bring its own AVERa back; the simulator's TR-042 knows only providers and producers.

## 6. A market deal in escrow

**The rule:** the buyer opens a deal on the terms both signed and pays the price into escrow; it is held, with a time
lock. Two of the parties (buyer, seller, and the relay if there is one) release it to the seller or refund it to the
buyer. Without a dispute it goes to the seller when the lock ends; the buyer may dispute before that, and an
unresolved dispute goes back to the buyer. A deal never fully paid in can be cancelled, and what arrived goes back.
**A relay is compensated in kind, with introductions, never in money** (Payment Rings OD-5, 12 Dec 2026).

| Layer | Where | Test |
|---|---|---|
| Specification | Payment Rings v0.0.6 OD-5; market formats v0.1–v0.5 (`averato_formats`) | the formats' vectors |
| Simulator | `ars_tr_ext.erl` TR-K05 OpenEscrow, TR-K06 DepositEscrow, TR-K07 ReleaseEscrow, TR-K10 RefundEscrow | `ars_tr_tests` |
| Contracts | `MarketEscrow.aes` (and `SessionEscrow`, the AVERa market): `open`, `on_receive`, `approve` (2 of the parties), `dispute` (the buyer, before the lock), `settle` (time decides), `cancel` | `market_escrow.test.js`: 7 tests (relay in introductions; 2 of 3; the time lock; an unresolved dispute; guards) |
| Gateway | `src/chain.mjs` `market_open` and the deal read | gateway tests |
| Ledger | `al_market.erl` `/v1/market/open` and the steps; the deal view | `al_SUITE` `a_market_deal_with_no_admin` |
| Messenger | `frontend/src/lib/marketfmt.js` (offers and purchases checked; `a_relay_paid_in_money` refused), `market.js` | `marketfmt.test.js`; `browser-market.cjs`, `browser-agent-market.cjs` |

**Divergence:**
1. **Money relay fees.** OD-5 says a relay is never paid in money, and the formats say the purchase's fee is "always
   0"; the Messenger refuses anything else. But the Ledger accepted a fee above 0 and passed it on, and the
   contracts still accept it (one contract test even pays a relay in money). A deal opened outside the Messenger
   could pay a relay in money. **Fixed in the Ledger (24 Dec 2026):** `relay_paid_in_money` (400) for a fee above 0,
   with a test. **Fixed in the contract (owner, 24 Dec 2026):** `MarketEscrow.open` refuses a fee above 0
   (`RELAY_PAID_IN_MONEY`), and the seller's bond and the fee payouts are gone. Its interface (ACI) is unchanged, so
   the gateway and the Messenger did not change. Both market escrows (AVER and AVERa) were replaced on the test
   network the same day; the live chain keeps the earlier escrow until the owner decides. `SessionEscrow` (metered
   sessions) never had a fee.

**Model difference:**
2. The simulator's escrow is a plain two-party escrow (release or refund); it has no relay, no time lock and no
   dispute. Market deals are not simulated as such.

## 7. Offline purse

**The rule:** online, the owner opens its purse, naming the wallet that signs its notes, and sets AVER aside (it stays
the owner's). Offline, its phone signs a note for a payee. Back online, anyone submits it; it pays once, from the
purse, if the signature and the purse's balance hold. The owner takes the rest back only after a notice period, so
notes already handed over still pay. No admin, no fee. The suggested size is about 14 days of a household's basket or
a firm's payroll, which the phone proposes (F-30).

| Layer | Where | Test |
|---|---|---|
| Specification | `docs/OFFLINE_PAYMENTS.md` v0.2; findings F-28, F-30 | — |
| Simulator | the Ledger-outage crisis with offline caps (`offline_cap_hh_days`, `offline_cap_firm_own_days`, `ars_study.erl`) | the outage studies |
| Contracts | `OfflinePurse.aes` `open`, `on_receive`, `redeem` (signature, once per owner/device/seq, within the balance), `release_request`, `release` (after the notice) | `offline_purse.test.js` "notes redeem once each, per device and in any order, never beyond the purse; release after notice" |
| Gateway | `src/chain.mjs` `purseOf` (with the signing wallet `eth`), `redeemNote`, `isRedeemed` | gateway tests |
| Ledger | `al_offline.erl`: the purse view, redeeming, `/v1/offline/purse/redeemed` | `al_SUITE` `offline_payments` |
| Messenger | `frontend/src/lib/offline.js`, `offlinefmt.js` (notes, the purse, the wallet warning) | `offlinefmt.test.js`; `browser-offline-purse.cjs` |

**Verified:** the contract, the gateway, the Ledger and the Messenger agree on the note, its signature and its
single redemption; each has a test.

**Gaps:**
1. **The suggested size** (14 days of the basket or payroll, which the design says the phone proposes, and which the
   simulator's outage studies use) is not proposed by the Messenger. Sent to the Messenger's maintainers.
2. **An account recovery does not move the purse's signing wallet** (found while filming, 23 Dec 2026): after a
   recovery, notes the new phone signs would be refused until the purse is opened again from it, which stops the old
   phone's unredeemed notes. The phone now warns about it (it reads `eth` from the purse view). The full fix is in the
   contract: let a recovery move the purse's wallet too, with a notice period for notes already handed over. To be
   designed with row 11.

## 8. Bulk payments and payroll

**The rule:** a payer prepares a batch (an id and the list of payees and amounts), funds it with exactly its total (its
own limits apply to the total), and it is paid out to every payee in one transaction, **all or none**. Each batch is
used once; one not yet paid out can be cancelled, and a funded one returns its total. A payroll of N wages needs two
signatures, not N. No admin, no fee.

| Layer | Where | Test |
|---|---|---|
| Specification | P-3 (bulk payments and payroll); `averato_ledger` spec | — |
| Simulator | wages paid month by month as transfers (`ars_econ.erl`, TR-007), with a working buffer of three days of wages | `ars_econ` tests |
| Contracts | `BulkPay.aes` `prepare`, `on_receive` (exactly the total), `pay` (all or none), `cancel` | `bulk_pay.test.js` "A payroll: prepared, paid in one transfer of exactly its total, all or none; used once; cancellable before payment" |
| Gateway | `src/chain.mjs` `bulkOf` and the batch steps | gateway tests |
| Ledger | `/v1/bulk-payments`, payroll runs and schedules (`al_payroll.erl`) | `al_SUITE` `bulk_payments`, `recurring_payroll` |
| Messenger | the company's payroll screens; the batch's words checked against the transaction | `txcheck.test.js` |

**Verified:** the contract, the Ledger and the Messenger agree; each has a test.

**Model difference:** the simulator pays each wage as its own transfer. The result for each payee is the same; the
simulator does not model a batch failing as a whole (for example a payee no longer allowed to receive).

## 9. Buying AVER from a licensed producer and selling it back

**The rule (owner's decisions OD-4 and OD-7, 12 Dec 2026):** for now, licensed producers are the ecosystem's only gate
to euros: a buyer orders AVER from a producer and pays the euros straight to it; a seller sells AVER back to a
producer. **One price in both directions:** the price of a kWh less a 5 % discount. Euros never move inside the
ecosystem. Selling back, the seller's AVER waits in an escrow, not in an account Averato controls, until the seller
confirms the euros arrived; the producer may decline; after a deadline (7 days) it goes back; disputes are settled by
the admin (2 of 3). The exchange ends when delivery issuance and credit are live, at a date to be published.

| Layer | Where | Test |
|---|---|---|
| Specification | Payment Rings v0.0.6 OD-4, OD-7, C-3; Ledger spec §7a (D14–D18) | — |
| Simulator | not modelled: its Gate refuses currency conversion by name (`ars_tr_it.erl`, `no_currency_conversion`) | — |
| Contracts | `AverEscrow.aes` `received` (deposited with `AverToken.deposit_escrow`, signed by the seller), `release` (the seller confirms), `refund` (the producer declines, or the deadline), the admin's dispute | `aver_escrow.test.js`: 5 tests |
| Gateway | the escrow steps in `src/chain.mjs` | gateway tests |
| Ledger | `al_exchange.erl`: one price both ways (the price of a kWh less `exchange_discount_pct`, 5 %), buy, sell, paid, deliver, the producer's sales account | `al_SUITE` `buy_from_a_producer_and_sell_back` |
| Messenger | `frontend/src/lib/aver.js` (the exchange calls) | none found |

**Verified:** the contract and the Ledger implement OD-4 and OD-7 as written, each with tests. Not in production: the
euro side, Averato Payments, is not live.

**Findings:**
1. **Model difference:** the simulator does not model the exchange that OD-4 keeps; its Gate refuses any currency
   conversion. Its results describe the economy after the exchange has ended.
2. **Wording in the specification:** a review table in v0.0.6 (§ on separation, "Citizens buy AVER for euros;
   merchants sell AVER back to producers for euros → remove currency conversion") reads as if the exchange were
   removed. It is the recommendation OD-4 then decided to keep for now; the table should say so.
3. **No Messenger test** of the exchange's words or amounts was found.

## 10. AVERi, the Investor Ring

**Two designs exist, and they are not the same:**

| | The built AVERi (Ledger spec §7b, D20–D21) | The simulator's Investor Ring (Payment Rings v0.0.6 §10, "CANDIDATE mechanism") |
|---|---|---|
| What it is | a payment step towards **legal partner shares** in a project's own company (ДПК) | **asset-specific capacity shares** in a project's output |
| Created | by the Ledger when Averato Payments confirms the euros reached the project's company; 1 AVERi = 1 MWh at the current price of a kWh (OD-10) | when a series is issued: each eligible investor's units = its euros / (capital / units) (TR-046, TR-047) |
| Ends | destroyed by the book keeper (VClaw) when the shares are entered in the book of partners, or on a refund | delivers output in kind (TR-048), can be written down (TR-051) |
| Moves between holders | **never** (no transfer, approve or sale back) | between eligible investors at the formula price only, falling with the remaining output (TR-052) |

| Layer | Where | Test |
|---|---|---|
| Specification | Payment Rings v0.0.6 §10 and OD-10; Ledger spec §7b | — |
| Simulator | `ars_tr_it.erl` TR-S01, TR-S02, TR-046, TR-047, TR-048, TR-051, TR-052, TR-053 | `ars_tr_it_tests` (e.g. `formula_price_transfer_test`) |
| Contracts | `AveriToken.aes` `set_project`, `allow`, `issue` (the issuer), `retire` (the book keeper), no transfers | `averi_token.test.js` |
| Ledger | `al_averi.erl`: projects, investors, purchases at a locked price, payment confirmed, VClaw retiring for shares; AVERi's books apart from AVER's | `al_SUITE` AVERi cases (`averi_*`) |
| Messenger | investing from the phone (the Investment Platform in citizen mode) | the Messenger's investment tests |

**Finding (owner to decide):** what the simulator says about the Investor Ring (capacity shares, output in kind,
transfers at the formula price) does not describe the AVERi that is built and tested, and the specification still
calls capacity shares a candidate. Either the specification adopts the built design and the simulator models it (a
payment towards legal shares; what investors then hold is outside the token ledgers), or AVERi grows towards capacity
shares. Until then, results about the Investor Ring should be read as a study of the candidate, not of AVERi.

## 11. Account recovery by trusted contacts

**The rule (P-6):** a person names up to 5 trusted contacts (their wallets) and how many must confirm (2 of 3 by
default in the Messenger). Enough of them sign the recovery text for a new wallet; after a waiting period (3 days on
the live chain) anyone finishes it. Until then the current key still works, so the person's old phone can cancel.
Only the account itself changes its key or its contacts (the CompanyAuth flaw, fixed 20 Dec 2026).

| Layer | Where | Test |
|---|---|---|
| Specification | P-6; `averato_ledger` spec; the Messenger's recovery documents | — |
| Simulator | not modelled | — |
| Contracts | `PersonAuth.aes` (and `FirmAuth.aes`) `set_contacts`, `start_recovery`, `cancel_recovery`, `finish_recovery`, `change_key` | `person_auth.test.js`: only the account changes its key or contacts; 2 of 3 confirm, the old phone cancels, it moves after the wait; it cannot finish early |
| Gateway | the recovery calls in `src/chain.mjs` | gateway tests |
| Ledger | `al_recovery.erl`: requests, confirmations, the sweep that finishes due recoveries | `al_SUITE` recovery cases |
| Messenger | the recovery screens (contacts, confirm, the old phone's warning, "Open my account") | the Messenger's recovery tests |

**Verified:** the rule is the same in the contract, the Ledger and the Messenger; filmed end to end on 23 Dec 2026.

**Gaps:**
1. **A refused finishing step was silent.** When the chain refused to finish a due recovery (for example `TOO_EARLY`
   on a quiet test chain, whose clock moves only with blocks), the Ledger's sweep ignored the answer and swallowed
   any crash, so a move just waited with nobody told why (seen while filming). **Fixed (24 Dec 2026):** both are now
   logged, and the sweep still tries again next time.
2. **A recovery does not move the offline purse's signing wallet:** see row 7.

## 12. A ring's vote and its anchor

**The rule:** a ring decides by public ballots, public only to its own members. Voting is mandatory: for now that means
reminders, a final notice and non-voters recorded (consequences are left for later, with safeguards against
exclusion). After a vote closes, **nothing readable about a ballot goes on the chain**: the Ledger anchors one value
per ring, proposal and version, the root of a Merkle tree over the ballot records (each leaf the BLAKE2b-256 of a
ballot's text with a secret nonce). Members check their own ballot against it inside the ring. Only the writer
anchors, once; a root is never overwritten.

| Layer | Where | Test |
|---|---|---|
| Specification | governance document (GV-01, §3.3); the Messenger's `docs/VOTING.md` | — |
| Simulator | not modelled | — |
| Contracts | `VoteAnchor.aes` `anchor` (the writer only, once) | `vote_anchor.test.js` "only the writer anchors, once; the root reads back; nothing else is stored" |
| Gateway | `src/votes.mjs` (the sealed ballot record) | `votes.test.js` |
| Ledger | `al_vote.erl`: proposals, ballots, reminders, non-voters, sealing and anchoring | `al_SUITE` `voting_in_the_consumer_ring` |
| Messenger | the ring's votes; checking one's own ballot against the root (`frontend/src/lib/votefmt.js`) | `votefmt.test.js` |

**Verified:** each layer applies the same rule and has a test; nothing about a ballot is readable on the chain.

## What is open (24 Dec 2026)

All twelve rows are worked through. On the test network, C8 and the agents' top-up (rows 1 and 5) were checked end
to end on 24 Dec 2026, from the contract through the Ledger to the phone, with a household whose credit was
restricted. Open, by who decides:

| # | Finding | Row | Who |
|---|---|---|---|
| 1 | Replace `EnergyMint` on the live chain with the fixes of rows 2 and 4 (oldest debt first; no credit while restricted; no limit below drawn), as on the test network | 2, 4 | owner (multisig) |
| 2 | Replace both market escrows on the live chain with the one that refuses a relay paid in money (done on the test network, 24 Dec) | 6 | owner |
| 3 | The Investor Ring: two designs (built AVERi vs. the specification's capacity shares) | 10 | owner |
| 4 | A recovery moves the offline purse's wallet too (a contract change) | 7, 11 | owner, then the platform |
| 5 | A company purse in the Messenger (14 days of payroll) | 7 | owner, then the Messenger |
| 6 | The rings bill says `blocked` for *restricted*; rename in a later API version | 1 | platform and Messenger |
| 7 | ~~The specification's review table on the euro exchange: say OD-4 kept it~~ done, 24 Dec | 9 | — |
| 8 | Model differences (essential first, classified credit debt, escrow, the exchange, payroll batches) stay documented | 3–9 | — |
