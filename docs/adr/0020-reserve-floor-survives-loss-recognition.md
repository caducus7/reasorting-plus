# 0020: loss recognition keeps the reserve floor

**Status:** Proposed. It amends spec 6.4, which touches funds, so it takes effect only with the
project owner's sign-off (merging this ADR's pull request).

**Touches:** `LedgerLib.recogniseLoss` only. No interface, event or error changes. `LossRecognised`
keeps its fields; only the split it reports changes. The indexer reads the split from the event and
needs no change.

## Problem

Spec 6.4 absorbed a recognised loss by "1. `reserve`, down to zero". Spec 6.5 and ADR 0013 §5 say
"sub-threshold rounding dust therefore falls on the reserve, not the last claimant". After any
recognised loss of at least the reserve, both cannot hold:

1. Recognition spends the whole reserve, including the 1 USDC floor.
2. `topUpLoss` clears `lossDebt` and nothing else, so the reserve stays at 0 (ADR 0010 §6).
3. Every later vault `withdraw` rounds shares up (ERC-4626) and costs the escrow up to 1 atomic unit.
   That is below `MIN_LOSS_ATOMIC`, so it is never booked (ADR 0009) and nothing gates on it.
4. With no reserve under it, that dust lands on whoever claims last. When only guests are owed (the
   loss already took the owner's credits), the last guest is short.

**Found by:** C9's invariant suite (`afterInvariant`, "guest not paid in full after drain") on
2026-12-08: 2 deposits, 2 cancellations, a deploy and a large vault loss, then the drain recognises
the loss, tops it up and pays out. The second guest was paid 1,413,313,140 of 1,413,313,141.

**Reproduced deterministically** by `testFuzz_F5_reserveFloorSurvivesALossSoGuestsArePaidInFull`
(`test/unit/VaultSafety.t.sol`) against a rate-priced ERC-4626 with no decimals offset, which rounds
like the production vault (Aave's StataTokenV2, ADR 0016). Before this change: "last guest paid in
full: 999999999 != 1000000000". The OpenZeppelin mock with offset 12 does not show it, because its
rounding unit is 10^-12 of an atomic unit.

The amount is one atomic unit per vault withdrawal, but it breaks money rule 1 (the owner takes
remainders) and spec 6.4's required test ("no sequence of valid operations reduces any guest's
credited refund or principal claim below the policy-derived figure"), and the contracts are immutable.

## Decision

Recognition spends only the reserve **above** `RESERVE_FLOOR`:

```
fromReserve = min(loss, max(reserve - RESERVE_FLOOR, 0))
```

then the owner's claim bucket, the owner's deferred yield and `lossDebt`, as before.

The floor is owner money either way: what it no longer absorbs goes to the owner's credits or to
`lossDebt`, which the owner tops up. Guests are no worse off in any state, and the floor is still
there after the top-up to take the rounding dust, as spec 6.5 intended.

Spec 6.4 now reads "1. `reserve` above `RESERVE_FLOOR`".

## Alternatives rejected

- **`topUpLoss` also refills the reserve to the floor.** It does not cover a loss that the reserve
  absorbs without creating debt (a reserve between 1 and 2 USDC), and it changes what `LossToppedUp`
  means to the indexer.
- **Gate owner and fee claims while `reserve < RESERVE_FLOOR`.** It pushes the owner to refill but
  does not protect the guest who claims before they do.
- **Operational only (runbook: refill the reserve after every top-up).** Leaves the contract's
  guarantee dependent on an off-chain step; spec 6.4's required test is about any valid sequence.

## Tests changed (figures only, each by exactly the 1 USDC floor)

- `Yield.t.sol`: `test_recogniseLoss_absorptionOrder` (fromReserve 99, reserve left 1 USDC),
  `_intoDebt` (debt about 1,000 instead of 999, used by six tests),
  `test_reserve_blockedDuringShortfallAndDebt` (debt 101 instead of 100).
- `VaultSafety.t.sol`: `test_F3_writeOffIsRecognisedThroughTheNormalLossOrder` (fromReserve 0).
- C9: `C9Adversarial.test_lossExactlyAtConfirmationWindowBoundary_spec6_4` and the handler's
  absorption model (`C9Handler._absorb`) follow the amended spec, as C9-fixes did for ADR 0013.
