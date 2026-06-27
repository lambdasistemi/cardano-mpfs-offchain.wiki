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

### Architectural pivot to fact-provider (PV)

- Opened [#257][i257] — server is a fact provider, client builds the transaction
- Opened [#256][i256] — verifier gap in cardano-mpfs-client
- Closed without merge [feat(request): atomic POST /tx/request/{insert,delete,update} #255][255] — superseded by pivot
- Merged [chore(constitution): amend Principle IV — Client-Side Transaction Construction (v2.0.0) #259][259]
- Opened [feat(api): pivot to fact-provider; client builds tx locally #260][260]

### Cross-target build infrastructure (PV)

- Opened [#258][i258] — Principle IX: stand up cardano-mpfs-client cross-target build infrastructure (WASM + JS)

## Sunday 17th

### Fact-provider pivot begins shipping (PV)

- Merged [feat(api): pivot to fact-provider; client builds tx locally #260][260]
- Opened [feat(boot): hard-swap POST /facts/boot for legacy boot tx #272][272]

## Monday 18th

### Boot endpoint (PV)

- Merged [feat(boot): hard-swap POST /facts/boot for legacy boot tx #272][272]
- Opened [feat(end): fact-provider pivot — POST /facts/end + endCageTx + verifyEndFacts #273][273]

## Tuesday 19th

### End + request-insert endpoints (PV)

- Merged [feat(end): fact-provider pivot — POST /facts/end + endCageTx + verifyEndFacts #273][273]
- Merged [feat(request-insert): hard-swap POST /facts/request/insert #274][274]
- Opened [feat(request-delete): hard-swap POST /facts/request/delete #277][277]

## Wednesday 20th

### Request-delete + coverage matrix (PV)

- Merged [feat(request-delete): hard-swap POST /facts/request/delete #277][277]
- Merged [test(devenv): local-cluster facts API coverage matrix #280][280]
- Opened [feat(retract): fact-provider pivot — POST /facts/retract + retractCageTx #281][281]

## Thursday 21st

### Retract endpoint (PV)

- Merged [feat(retract): fact-provider pivot — POST /facts/retract + retractCageTx #281][281]
- Opened [feat(request-update): fact-provider pivot — POST /facts/request/update + requestUpdateCageTx #282][282]

## Monday 25th

### Request-update + trie lookup fix (PV)

- Merged [feat(request-update): fact-provider pivot — POST /facts/request/update + requestUpdateCageTx #282][282]
- Opened [Trie.lookup returns value-bearing bytes #284][284]

## Wednesday 27th

### Trie fix + update endpoint (PV)

- Merged [Trie.lookup returns value-bearing bytes (fixes #247) #284][284]
- Opened [feat(update): fact-provider pivot — POST /facts/update + updateCageTx #285][285]

## Thursday 28th

### Update + reject endpoints (PV)

- Merged [feat(update): fact-provider pivot — POST /facts/update + updateCageTx #285][285]
- Merged [feat(reject): fact-provider pivot — POST /facts/reject + rejectCageTx #286][286]

## Friday 29th

### Submit, workflows, WASM verifier, CLI (PV)

- Merged [feat(submit): add POST /submit endpoint #292][292]
- Merged [feat(289): cardano-mpfs-workflows package #293][293]
- Merged [feat(258): WASM + JS cross-target verifier build (Principle IX) #296][296] — closed [#258][i258]
- Merged [feat(cli): mpfs-cli — Haskell command-line front-end for MPFS #298][298]

## Saturday 30th

### Cardano stack bump + cage-tx carve (PV)

- Merged [chore(deps): May-2026 cardano stack bump #300][300]
- Opened [refactor(cage): carve cage-tx package mirroring verifier carve #301][301]

## Sunday 31st

### Cage-tx carve + MPFS browser SPA (PV)

- Merged [refactor(cage): carve cage-tx package mirroring verifier carve #301][301]
- Merged [feat(mpfs-spa): MPFS browser SPA (PureScript + Material UI) #302][302]

[244]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/244
[251]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/251
[253]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/253
[255]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/255
[259]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/259
[260]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/260
[272]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/272
[273]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/273
[274]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/274
[277]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/277
[280]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/280
[281]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/281
[282]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/282
[284]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/284
[285]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/285
[286]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/286
[292]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/292
[293]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/293
[296]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/296
[298]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/298
[300]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/300
[301]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/301
[302]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/302
[i243]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/243
[i250]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/250
[i252]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/252
[i254]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/254
[i256]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/256
[i257]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/257
[i258]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/258
