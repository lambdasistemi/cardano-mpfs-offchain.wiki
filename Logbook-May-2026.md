# Logbook — May 2026

## Friday 1st

### Trust-minimised cage state reads — US1 (PV)

Issue: [#243][i243]

- Merged [US1 — trust-minimised cage state reads #244][244] — slice 1 of [#243][i243]

### Atomic boot handler scaffolding (PV)

Issue: [#250][i250]

- Closed without merge [fix(boot): indexer-only POST /tx/boot #251][251] — superseded by atomic approach
- Opened [#250][i250] — proof-bearing handlers do torn reads

## Saturday 2nd

### Atomic boot handler (PV)

Issue: [#252][i252]

- Opened [#252][i252] — remove `Provider.queryUTxOs` (cardano-node O(total UTxOs) linear scan)

## Sunday 3rd

### Atomic boot handler (PV)

- Merged [feat(boot): atomic POST /tx/boot #253][253] — drop `queryUTxOs`, single-transaction indexer read

### Multi-band snapshots (PV)

- Opened [#254][i254] — serve proof-bearing responses anchored to client-chosen rollback-stable points

## Monday 4th

### Architectural pivot (PV)

- Opened [#257][i257] — server is a fact provider, client builds the transaction
- Opened [#256][i256] — verifier gap in cardano-mpfs-client (boot envelope verifier doesn't enforce destination + value-conservation)
- Closed without merge [feat(request): atomic POST /tx/request/{insert,delete,update} #255][255] — superseded by architectural pivot

### Cross-target build infrastructure (PV)

- Opened [#258][i258] — Principle IX: stand up cardano-mpfs-client cross-target build infrastructure (WASM + JS)

[244]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/244
[251]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/251
[253]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/253
[255]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/255
[i243]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/243
[i250]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/250
[i252]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/252
[i254]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/254
[i256]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/256
[i257]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/257
[i258]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/258
