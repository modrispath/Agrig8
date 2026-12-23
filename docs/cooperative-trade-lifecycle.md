# How an Amana trade works: a guide for cooperatives

This guide explains, in plain language, what happens to the goods and the
money in an Amana trade — from the moment a trade is created to the final
payout. It follows the same order as the "How It Works" section of the
[project README](../README.md).

The one idea to remember: **the buyer's money is locked in escrow before the
goods travel, and it only moves when delivery is confirmed or a dispute is
settled.** Neither side has to "send first" and hope.

![Sequence diagram: seller lists goods, buyer deposits into escrow, seller dispatches with a manifest, buyer confirms delivery or raises a dispute, a mediator settles any dispute, and the contract pays out.](assets/lifecycle/trade-sequence.svg)

## The trade, step by step

### 1. Trade creation — agreeing the deal (README step 1: Initiate)

The seller lists the produce. The buyer starts a trade for an agreed amount.

Before any money moves, both sides also agree how a loss would be shared if
the delivery goes partially wrong. This is the **loss ratio**: for example,
"the buyer carries 60% of any loss and the seller carries 40%." The two
shares always add up to 100%. Once the trade is created, this agreement
cannot be changed for that trade — changing it means cancelling and creating
a new trade. Agree it carefully, while everyone is calm, not after a problem.

What the seller is committing to: supplying the goods as listed, and sharing
the dispatch details in step 3. What the buyer is committing to: paying into
escrow in step 2, and confirming or disputing the delivery honestly in
step 4.

### 2. Deposit into escrow — the money is locked (README steps 1–2: Initiate, Lock)

The buyer deposits the trade amount. The funds are converted to cNGN (a
stablecoin, a digital token designed to hold a steady value) and locked in
the escrow contract, together with the agreed loss ratio.

While the money is locked:

- the seller cannot take it early;
- the buyer cannot quietly take it back;
- it moves only at settlement (step 7), or if the trade is cancelled under
  the rules below.

The seller can now dispatch the goods knowing the money exists and is set
aside for this trade.

### 3. Delivery and manifest evidence (README step 3: Dispatch)

The seller provides the driver's name, phone number, and vehicle manifest —
the record of what was loaded, on which vehicle, and who is carrying it.
This manifest is the shared evidence of what left the seller's hands.

On arrival, the buyer checks the goods against the manifest and records
proof of delivery, such as a confirmation video. If something is missing or
damaged, the buyer records that instead, with the driver affirming what
happened. Clear evidence at this moment is what makes step 5 fair and fast,
so take the video before unloading disputes begin, not after.

### 4. Staged releases — being paid in parts, if agreed

Some trades are not paid in one go. A trade can be split into **tranches**:
agreed parts of the total that are released one at a time as milestones are
met — for example, 50% when delivery is confirmed and 50% after an agreed
inspection window.

Rules that protect both sides:

- Every tranche must be a positive amount, and the tranches must add up to
  exactly the trade amount. No money is created or lost between tranches.
- Each released tranche is paid to the seller minus its share of the
  platform fee (see step 7).
- The trade stays open ("Delivered") between tranches and only closes
  ("Completed") when the final tranche is released.
- Staged releases are switched on by the platform for the pilot; if they are
  not enabled for your trade, the whole amount is released in one payment,
  as before.

This model is recorded in
[ADR-006: Staged Releases Tranche Model](adr/ADR-006-staged-releases-tranche-model.md).

### 5. Dispute and mediation — when delivery goes wrong (README step 4: Verification)

If the goods arrive short, damaged, or not at all, the buyer raises a
**dispute** and submits the evidence: the video of the loss or damage, with
the driver's affirmation. A **mediator** — a neutral reviewer — looks at the
manifest and the evidence and decides one thing: **what share of the total
the seller has earned** (anywhere from 0% to 100%).

What a mediator can do:

- review the manifest, videos, and driver affirmation;
- rule that the seller earned all, none, or part of the total.

What a mediator cannot do:

- change the loss ratio. That was agreed by the buyer and seller at trade
  creation and stays fixed, so no mediator can rewrite your deal;
- hold or hand over the money personally. The escrow contract makes the
  payments once the ruling is recorded.

For high-value disputes, the platform can require a **mediator quorum**:
several mediators vote, and one outcome must gather enough agreement before
it settles, instead of a single mediator deciding alone. If the votes are
tied and the voting window passes, the outcome that refunds the buyer more
wins, because the buyer's money is the money being held. See
[mediator quorum](mediator-quorum.md) for the details.

### 6. Partial-loss sharing — splitting a loss you pre-agreed to share

Most delivery problems are partial: some bags damaged, goods late but
usable. The payout reflects that instead of being all-or-nothing.

Two numbers decide the split, and they come from different people:

1. The mediator's ruling: what share the seller earned.
2. Your pre-agreed loss ratio: how the remaining loss is shared.

**Worked example.** A trade is worth 10,000. At creation, buyer and seller
agreed the buyer carries 60% of any loss and the seller 40%. Part of the
delivery is damaged, and the mediator rules the seller earned 70% — so the
loss is 30% of 10,000, which is 3,000. That loss is shared 60/40: the buyer
absorbs 1,800 and the seller absorbs 1,200. The seller is therefore paid
10,000 − 1,200 = 8,800 before the platform fee, and the buyer is refunded
1,200.

Notice what this means in plain terms: because the buyer agreed to carry
more of the risk, the buyer is not refunded the full 3,000 loss. That is the
deal working as agreed — which is why the loss ratio deserves a real
conversation at step 1.

This model is recorded in
[ADR-002: Escrow Loss-Sharing Model](adr/ADR-002-escrow-loss-sharing-model.md).

### 7. Payout — settlement (README step 5: Settlement)

At settlement the escrow pays out and the trade closes:

- **Delivery confirmed:** the seller receives the trade amount (in tranches,
  if staged releases were agreed), minus the platform fee.
- **Dispute settled:** the seller receives their share and the buyer is
  refunded theirs, as in the example above.
- **Platform fee:** a flat 1% fee is deducted from the seller's portion
  only. A buyer who is refunded is never charged a fee on money they are
  getting back. In the worked example, the fee is 1% of 8,800 = 88, so the
  seller receives 8,712, the buyer 1,200, and the platform 88 — adding up
  to exactly the original 10,000.

A trade can also end by **cancellation**: the buyer can cancel before
funding the escrow, and a funded trade can be cancelled after it expires.
Cancelled trades return the escrowed funds to the buyer.

## The states you will see

![State diagram: Created, Funded, Delivered for staged trades, Completed, Disputed, Resolved, and Cancelled, with the actions that move a trade between them.](assets/lifecycle/trade-state.svg)

| State | What it means for the cooperative |
| --- | --- |
| Created | The deal is agreed, including the loss ratio. No money has moved yet. |
| Funded | The buyer's money is locked in escrow. It is safe to dispatch. |
| Delivered | Delivery is confirmed and a staged trade still has tranches to release. |
| Disputed | The buyer has challenged the delivery. Funds stay locked while a mediator reviews the evidence. |
| Resolved | A mediator (or mediator quorum) has ruled. Payout follows the ruling and the loss ratio. |
| Completed | All payouts are done. The trade is closed. |
| Cancelled | The trade ended without settlement — cancelled before funding, or after expiry. Escrowed funds return to the buyer. |

These states match the backend trade state machine described in
[trade state machine recovery](../backend/docs/trade-state-machine-recovery.md).

## Glossary

Terms you may see in the app, in plain language:

- **Escrow** — money held by a neutral contract, locked until the trade's
  conditions are met. Neither buyer nor seller can move it alone.
- **Tranche** — one agreed part of a staged payment. All tranches together
  add up to exactly the trade amount.
- **Staged release** — paying the seller in tranches as milestones (such as
  delivery, then inspection) are met, instead of one single payment.
- **Manifest** — the dispatch record: what was loaded, on which vehicle,
  and the driver's name and phone number.
- **Proof of delivery** — evidence recorded on arrival, such as the buyer's
  confirmation video, showing the state of the goods.
- **Dispute** — the buyer's formal challenge to a delivery, backed by
  evidence of loss or damage.
- **Mediator** — a neutral reviewer who examines the evidence and rules what
  share of the total the seller earned. A mediator cannot change the loss
  ratio.
- **Mediator quorum** — for high-value disputes, a requirement that several
  mediators agree on one outcome before it settles. See
  [mediator quorum](mediator-quorum.md).
- **Loss ratio** — the pre-agreed split of any loss between buyer and
  seller (for example 60/40), fixed when the trade is created.
- **Platform fee** — the flat 1% deducted from the seller's portion at
  payout. Refunds to the buyer are not charged this fee.
- **cNGN / stablecoin** — a digital token designed to hold a steady value,
  which the escrow holds while the goods travel.
- **Trust score** — a reputation number from 0 to 100 that rises with
  completed trades and falls with disputes. New accounts start at 50. How it
  is calculated is documented in the
  [trust score data dictionary](trust-score-data-dictionary.md).
- **Settlement / payout** — the final movement of money out of escrow to the
  seller, the buyer, and the platform, closing the trade.

## Printable version for cooperative meetings

A one-page version of this guide, designed to print on a single sheet, is
available as
[cooperative-trade-lifecycle-printable.html](assets/lifecycle/cooperative-trade-lifecycle-printable.html).
Open it in a browser and print (or save as PDF) for meetings.
