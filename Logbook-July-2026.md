# Logbook — July 2026

## Wednesday 1st

### cage-helper WASM cross-target (PV)

- Merged [feat(wasm): cage-helper wasm cross-target (#258) #385][385]

## Thursday 2nd

### Onchain staking-script bump (PV)

- Merged [feat(#378): bump onchain to staking-script release, wire cfgStakeScript #382][382]

> **Week of Jul 6** — Onchain integration deepened: the onchain pin was bumped again to
> adopt the previousPolicies state parameter, threaded through state-script hashing and
> the CLI and e2e boot configs. Alongside, a fix opened to keep the collateral input
> disjoint from spent inputs so cage transactions stay wallet-signable, and the
> /facts/boot endpoint was extended to accept multiple wallet addresses.

## Wednesday 8th

### Onchain pin bump + previousPolicies (PV)

- Merged [Bump onchain pin and apply previousPolicies state param #389][389]
- Opened [fix(cage): collateral input must be disjoint from spent inputs (wallet-signable) #387][387]

## Friday 10th

### Multi-address /facts/boot (PV)

- Opened [feat(http): /facts/boot accepts multiple wallet addresses #390][390] — `POST /facts/boot` now takes a list of addresses and returns the merged `wallet_utxos`, each with an inclusion proof against a single snapshot root; back-compat single-address form kept. Unblocks the browser register path so a wallet with coins spread across addresses is seen in full.

> **Week of Jul 20** — A quiet week on the codebase itself: the only recorded action is
> closing out the proof-bearing-reads atomicity audit opened back in June, confirming the
> remaining non-atomic handlers were already covered by the earlier atomic-reads fix and
> no further code changes were required.

## Friday 24th

### Proof-bearing reads atomicity audit closed (PV)

- Closed [#327][i327] — audit tracked four still-non-atomic proof-bearing read handlers; resolved by the atomic-reads fix already on `main` (#328), no remaining violations

[382]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/382
[385]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/385
[387]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/387
[389]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/389
[390]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/390
[i327]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/327
