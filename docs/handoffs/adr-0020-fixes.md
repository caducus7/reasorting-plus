# ADR 0020 fixes handoff (2026-12-08)

## Done

- **Guest shortfall after a recognised loss.** C9's suite found a 6-step sequence that left the last
  guest 1 atomic unit short. Root cause and fix in `docs/adr/0020`: recognition no longer spends the
  1 USDC reserve floor, so it is still there to absorb withdrawal rounding after a top-up.
  One-line change in `LedgerLib.recogniseLoss`; spec 6.4 and section 16 updated.
- **Regression tests first:** `test_replay_lastGuestPaidInFullAfterLossAndTopUp_ADR0020` in C9's
  `C9Invariants.t.sol` replays the shrunk 6-call sequence exactly.
  `testFuzz_F5_reserveFloorSurvivesALossSoGuestsArePaidInFull` (unit, rate-priced vault) failed
  before the fix ("last guest paid in full: 999999999 != 1000000000") and passes after.
- **ical-sync parser tests pinned to a fixed clock.** Four tests in `test/parse.test.ts` used
  October 2026 fixtures without `now`, so they started failing once those stays were more than 30
  days in the past. The parser was right; the tests now pass `now: 2026-10-01`.

## Not done

- Fork tests (`test/fork/*`) not run: no `BASE_RPC_URL` in this environment. The fix does not touch
  the vault integration, but the StataTokenV2 fork suite should be re-run before merge.
- `slither` not run (not installed here).

## Tests

- `forge test --offline --no-match-path 'test/fork/*'`: 262 passed, 0 failed (24 suites). Before the
  fix the same command gave 259 passed, 1 failed (the C9 `afterInvariant` sequence).
- `FOUNDRY_PROFILE=ci forge test --offline --match-path 'test/invariant/*'`: 61 passed, 0 failed
  (1,000 runs per invariant, 100,000 to 150,000 calls each), 368 s.
- `pnpm -r --no-bail test` (Postgres 16 on 127.0.0.1:5432, user `chain`): all packages pass,
  including ical-sync 32/32 and indexer 70/70 (its Anvil acceptance deploys the changed contracts).
- `pnpm --filter @chain/abi generate`: no diff (no interface change).

## Deviations from spec

- Spec 6.4's absorption order is amended by ADR 0020 (proposed; owner sign-off is the merge).

## Spec concerns

None new.

## Interfaces changed

None. `LossRecognised` reports a different split; the indexer reads it from the event.

## Blocked

Nothing. The project owner signs off ADR 0020 by merging, or rejects it.
