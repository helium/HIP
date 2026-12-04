---
authors:
  - "@madninja"
start-date: 2026-11-13
category: Economic, Technical
original-hip-pr:
tracking-issue:
vote-requirements: veHNT Holders
status: Draft
---

# Paying Out Unclaimed Rewards and L1 Balances, and Closing the IOT and MOBILE Treasuries

## Summary

[HIP-138][hip-138] ended IOT and MOBILE emissions and left their treasuries open for redemption with no end date. The September 2026 loss showed the risk of keeping these accounts open indefinitely. This HIP pays unclaimed IOT and MOBILE rewards in HNT, delivers unclaimed L1 balances to their owners in HNT, claims HNT rewards automatically once they are 90 days old, and closes the IOT and MOBILE treasuries nine months after deployment, reversing HIP-138's open-ended redemption.

## Motivation

This proposal covers three kinds of protocol accounts that hold significant value and that earlier HIPs left open with no end date:

- **L1 migration escrow.** Holds the L1 balances moved to Solana under [HIP-70][hip-70] that owners have not claimed. Claims have no deadline; as of September 18, 2026, about 216,000 wallets had not claimed.
- **Rewards escrows.** Hold Hotspot rewards in HNT, IOT and MOBILE until claimed. [HIP-138][hip-138] ended IOT and MOBILE emissions, but unclaimed rewards can still be claimed with no end date, and unclaimed HNT rewards build up in the HNT rewards escrow.
- **Treasuries (swap escrows).** Hold the HNT that IOT and MOBILE holders redeem their tokens for at a fixed rate, mostly through Jupiter. [HIP-138][hip-138] left redemption open with no end date.

Balances on November 30, 2026, with IOT and MOBILE also shown at their treasury value:

| Account | Holds | HNT value |
|---|---|---|
| L1 migration escrow | 1.85M HNT, 227.7M IOT, 202.2M MOBILE, 321.8M DC | 1.91M HNT plus DC |
| HNT rewards escrow | 1.08M HNT | 1.08M HNT |
| IOT rewards escrow | 6.97B IOT | 1.05M HNT |
| MOBILE rewards escrow | 15.3M MOBILE | 2k HNT |
| IOT treasury | 2.23M HNT | 2.23M HNT |
| MOBILE treasury | 5.28M HNT | 5.28M HNT |

Each needs programs, oracles and services to keep running with no end date.

On September 14, 2026, a single wallet took funds worth about 580,000 HNT from the three rewards escrows (the September 2026 loss). The MOBILE rewards escrow can no longer pay all outstanding MOBILE rewards, and buying IOT or MOBILE to refill the escrows would move their price.

**Why close the treasuries.** [HIP-138][hip-138] was presented with redemption running indefinitely, and this proposal reverses that. In the September 2026 loss, the IOT and MOBILE taken were redeemed for HNT at the treasuries. The treasuries turn any stolen IOT or MOBILE, from protocol accounts, wallets or exchanges, into HNT, and they hold 7.5M HNT behind programs that must stay maintained and upgradeable for as long as redemption is open. With no new emissions the treasuries shrink, but they do not empty while unredeemed tokens remain, so that exposure has no end date. A fixed close with nine months' notice lets every holder redeem at the same rate and ends it.

## Stakeholders

- Hotspot owners with unclaimed IOT or MOBILE rewards, who receive HNT instead.
- Hotspot owners who leave HNT rewards unclaimed, whose rewards are claimed for them once 90 days old, less the cost of the claim.
- IOT and MOBILE holders, who can redeem until the treasuries close.
- Holders of unclaimed L1 balances, who receive their balance in HNT without claiming, less the cost of delivery.
- veHNT holders, who vote on this proposal.
- Nova Labs, which funds any shortfall in rewards caused by the September 2026 loss.

Feedback is collected on this HIP's pull request and in the Helium community Discord.

## Detailed Explanation

We propose to:

1. End IOT and MOBILE reward claims 30 days after deployment (T1), and convert unclaimed IOT and MOBILE rewards to HNT at the treasury rate, claimable through the existing HNT claim.
2. Redeem the IOT and MOBILE held in the rewards escrows at the treasuries to fund the converted rewards.
3. From T1, claim HNT rewards automatically for Hotspots that leave them unclaimed for 90 days, so the HNT rewards escrow holds about 90 days of unclaimed rewards.
4. At T1, end L1 migration claims and deliver unclaimed L1 balances to their owners' Solana wallets in HNT.
5. Close the IOT and MOBILE treasuries nine months after deployment (T2), with the date set on chain at deployment.

### Rewards Conversion

The treasury rate is the HNT held by a treasury divided by the token's supply, and it does not change as others redeem. On November 30, 2026, it was 0.000151 HNT per IOT and 0.000134 HNT per MOBILE. Each Hotspot owner receives what they would have received by claiming and redeeming. Converted rewards are added to each Hotspot's HNT rewards, and the per-Hotspot amounts are published before claims open.

### Automatic Claims

Each month, the HNT rewards of every Hotspot that has not claimed up to its total from 90 days earlier are claimed for it. The claim pays exactly where the owner's own claim would: the current owner, or the rewards destination if one is set. The cost of the claim, mainly the one-time cost of creating the accounts it needs, is deducted from the amount claimed. A Hotspot is claimed only if at least 5 HNT remains after the cost; smaller amounts stay claimable and are included in a later run.

Converted IOT and MOBILE rewards are HNT rewards, so they are claimed the same way. Owners can still claim at any time, manually or through automatic claiming they fund themselves.

### Shortfall

As of November 30, 2026, after redeeming the escrowed IOT and MOBILE, the HNT rewards escrow would cover about 79% of all outstanding rewards. Nova Labs adds HNT to the HNT rewards escrow whenever claims would exceed its balance, up to the September 2026 loss of about 580,000 HNT. Because automatic claims pay out outstanding rewards, most of this is needed within about 90 days of T1.

### Treasuries

Treasuries work as today until T2, including the daily redemption limit of 20% of each treasury's balance; a larger redemption is spread over several days. Holders are notified repeatedly before T2.

The treasuries stay open until T2 without other changes: redemption is the only way HNT leaves a treasury, no new IOT or MOBILE can be minted, and treasury settings cannot change except for the closing date this proposal sets. These limits bound the exposure during the notice period; closing the treasuries ends it. Converting the protocol's own IOT, about 47% of IOT supply on November 30, 2026, also removes the largest balance that could be taken and redeemed.

veIOT and veMOBILE positions were unlocked under [HIP-141][hip-141]. As of November 14, 2026, 120M IOT and 79M MOBILE remain in them and can be withdrawn and redeemed before T2.

### L1 Migration

Until T1, owners can claim their L1 balance in full as today. At T1, the unclaimed balances are recorded and published, and claims end. The IOT and MOBILE in the escrow are redeemed at the treasury rate, and each wallet receives its balance in HNT, less the cost of delivery, mainly the cost of creating the wallet's HNT account (about 0.5 HNT on November 30, 2026). Delivering a balance requires at least 5 HNT to remain after that cost, which reaches TBD wallets and TBD of the unclaimed value. Smaller balances and the escrow's DC are burned.

### After T2

- IOT and MOBILE can be held and traded but not redeemed. Remaining treasury HNT is burned, as [HIP-138][hip-138] does with unallocated emissions.
- HNT rewards, including converted rewards, remain claimable.

## Drawbacks

- Closing the treasuries reverses [HIP-138][hip-138]'s provision that holders may redeem at any time. Holders have nine months' notice.
- MOBILE has at times traded above its treasury rate; converted MOBILE rewards are paid at the treasury rate.
- Wallets will show unclaimed IOT and MOBILE rewards drop to zero at T1 while HNT rewards rise.
- L1 balances below the delivery minimum are burned at T1 if not claimed before then.
- Automatic claims deduct their cost from the amount claimed.

## Rationale and Alternatives

The parts depend on each other: converted rewards and delivered L1 balances are funded by redeeming at the treasuries before they close.

- **Hold escrow balances in a separate reserve.** Limits what a single failure can take, but needs a second set of signers, and unclaimed rewards keep building up with no end date.
- **Keep the treasuries open indefinitely.** Preserves [HIP-138][hip-138]'s provision, but keeps programs and integrations running with no end date.
- **Buy IOT and MOBILE to refill the escrows.** Moves the market price.
- **Fund the shortfall from treasury HNT left after T2.** The amount is unknown until T2, while claims begin at T1.
- **Move unclaimed L1 balances to a community fund.** Transfers balances that belong to identifiable holders.

## Unresolved Questions

None at this time.

## Deployment Impact

We leave the implementation to the Helium Core Developers. Program changes are audited before deployment. HNT claims, wallets and apps work as today, and IOT and MOBILE holders redeem through the same wallets and aggregators until T2.

## Success Metrics

- Converted rewards are claimable at T1, and no HNT claim fails for lack of funds.
- From 90 days after T1, the HNT rewards escrow holds no more than about 90 days of unclaimed rewards.
- L1 balances are delivered within 60 days of T1.
- Treasury redemptions stop at T2.

[hip-70]: ./0070-scaling-helium.md
[hip-138]: ./0138-return-to-hnt.md
[hip-141]: ./0141-single-token-governance-and-release-proposals.md
