## Saturday 15th

### Repository setup (PV)

- Created `paolino/cardano-mpfs-offchain` repo
- Merged [feat: initial MPF library #1][1] — extracted MPF implementation from haskell-csmt, 16-ary Merkle Patricia Forestry with Blake2b-256, Aiken-compatible proof generation, pure and RocksDB backends
- Merged [docs: TypeScript singleton map #2][2] — maps 6 TypeScript singletons, dependency graph, Haskell record-of-functions signatures
- Merged [feat: MkDocs architecture documentation #3][3] — Material theme, mermaid diagrams, docs CI
- Merged [feat: add Haskell singleton interfaces #4][4] — record-of-functions interfaces for Provider, TrieManager, State, Indexer, Submitter, TxBuilder, Context
- Merged [fix: use nix build for CI #6][6]
- Merged [feat: populate offchain interfaces with real types #7][7] — replaced placeholder types with proper newtypes, Cardano primitives as ByteString-wrapped newtypes
- Merged [fix: apply fourmolu and cabal-fmt formatting #8][8]
- Merged [fix: apply fourmolu formatting to all source files #9][9]

## Monday 16th

### Testing (PV)

- Merged [test: add Trie and TrieManager interface tests #10][10] — mock Trie IO with pure backend, Aiken-compatible test vectors, property tests
- Merged [test: add more unit tests #11][11] — DeletionSpec, PureSpec, SerializeSpec

### Library improvements (PV)

Issues: [#12][i12], [#13][i13]

- Merged [feat: add mock implementations for all offchain interfaces #14][14] — reusable library modules under `Cardano.MPFS.Mock.*` and `Cardano.MPFS.Trie.*`
- Merged [fix: replace block-beta mermaid diagrams with flowchart TD #15][15]
- Merged [feat: Aiken-compatible proof serialization #16][16] — `serializeProof` encoding to PlutusData CBOR, byte-identical cross-validation against Aiken
- Merged [refactor: rename haskell-mpfs to merkle-patricia-forestry #17][17]
- Merged [docs: update PLAN.md with Phase 0 completion summary #18][18]
- Merged [feat: add simple balanceTx for fee-paying UTxO #19][19] — pure `balanceTx` with fee estimation, 4 property tests
- Merged [feat: add CIP-57 blueprint validation for on-chain types #20][20] — CIP-57 schema parser, PlutusData validator, roundtrip property tests
- Closed [#12][i12], [#13][i13]

[1]: https://github.com/paolino/cardano-mpfs-offchain/pull/1
[2]: https://github.com/paolino/cardano-mpfs-offchain/pull/2
[3]: https://github.com/paolino/cardano-mpfs-offchain/pull/3
[4]: https://github.com/paolino/cardano-mpfs-offchain/pull/4
[6]: https://github.com/paolino/cardano-mpfs-offchain/pull/6
[7]: https://github.com/paolino/cardano-mpfs-offchain/pull/7
[8]: https://github.com/paolino/cardano-mpfs-offchain/pull/8
[9]: https://github.com/paolino/cardano-mpfs-offchain/pull/9
[10]: https://github.com/paolino/cardano-mpfs-offchain/pull/10
[11]: https://github.com/paolino/cardano-mpfs-offchain/pull/11
[14]: https://github.com/paolino/cardano-mpfs-offchain/pull/14
[15]: https://github.com/paolino/cardano-mpfs-offchain/pull/15
[16]: https://github.com/paolino/cardano-mpfs-offchain/pull/16
[17]: https://github.com/paolino/cardano-mpfs-offchain/pull/17
[18]: https://github.com/paolino/cardano-mpfs-offchain/pull/18
[19]: https://github.com/paolino/cardano-mpfs-offchain/pull/19
[20]: https://github.com/paolino/cardano-mpfs-offchain/pull/20
[i12]: https://github.com/paolino/cardano-mpfs-offchain/issues/12
[i13]: https://github.com/paolino/cardano-mpfs-offchain/issues/13

## Wednesday 18th

### N2C protocol (PV)

- Merged [feat: N2C client, provider, submitter, balance, and E2E tests #21][21] — N2C LocalStateQuery and LocalTxSubmission clients, `mkNodeClientProvider` backed by LSQ, `mkN2CSubmitter`, `balanceTx` fixpoint fee estimation, E2E tests with cardano-node subprocess

### Documentation (PV)

- Merged [docs: update architecture docs to match current code #22][22] — corrected type signatures and function names, removed aspirational database.md, added testing.md for E2E setup, updated README for multi-package repo

### Transaction builders (PV)

- Merged [feat: real transaction builders + blueprint integration #23][23] — on-chain blueprint integration, bootToken tests, real Cardano transaction builders synced with on-chain types

## Thursday 19th

### E2E and time params (PV)

- Merged [feat: move time params from validator params to State datum #25][25] — aligned with on-chain contract refactor
- Merged [feat: E2E cage flow test with real Plutus evaluation #26][26] — Aiken simulate for E2E script evaluation, fixed UTxO selection and ExUnits, systemStart alignment

### Open work (PV)

- Opened [#24][i24] — per-token completeness proof strategy

## Friday 20th

### Phase 4: Indexer and persistence (PV)

- Merged [docs: update PLAN.md to reflect completed phases 0-3 #27][27]
- Merged [feat: Phase 4 — indexer + persistence #28][28] — Lean 4 testable properties, design documentation for indexer and persistence layer
- Merged [feat: Phase 4 — cage persistent state #29][29] — Columns, Codecs, Persistent modules with round-trip tests, Lean theorems for codec inverse properties, fixed inversesOf bug
- Opened [feat: complete Phase 4 — indexer, block processor, persistent backends #30][30] (Merged [Tue 24th][30])

## Monday 23rd

### Phase 4: Indexer pipeline (PV)

Issues: [#36][i36], [#39][i39]

- Merged [feat: E2E indexer tests for cage event detection #31][31]
- Merged [Resolve Phase 4 open design questions #41][41]
- Merged [fix: get insert proofs after applying operation #42][42]
- Closed [#36][i36], [#39][i39]

### Phase 4 planning (PV)

- Opened [#32][i32] — implement CageFollower block processor
- Opened [#33][i33] — implement persistent TrieManager backed by RocksDB
- Opened [#34][i34] — implement rollback handling with inverse operations
- Opened [#35][i35] — implement endToken (burn) tx builder
- Opened [#37][i37] — update Application wiring for dual N2C connections
- Opened [#38][i38] — E2E tests for full persistent indexing pipeline
- Opened [#40][i40] — configure RocksDB prefix bloom filters for trie column families

## Tuesday 24th

### Phase 4: Persistent backends (PV)

Issues: [#32][i32], [#33][i33]

- Merged [feat: complete Phase 4 — indexer, block processor, persistent backends #30][30] — cage event detection, block processor, persistent backends
- Merged [feat: Phase 4 completion — persistent backends, speculation, Lean proofs #48][48] — speculative trie for safe proof computation, adapted to rocksdb-kv-transactions snapshot API
- Closed [#32][i32], [#33][i33]

### Testing planning (PV)

- Opened [#43][i43] — unit tests for detectCageEvents transaction scanner
- Opened [#44][i44] — unit tests for processCageBlock and extractConwayTxs
- Opened [#45][i45] — refactor: replace fragile drop 3 column family indexing
- Opened [#46][i46] — ci: ensure MPFS_BLUEPRINT-gated tests run in CI
- Opened [#47][i47] — property-based validity tests for TxBuilder.Real

## Wednesday 25th

### Rollback and transaction builders (PV)

Issues: [#34][i34], [#35][i35]

- Merged [feat: implement rollback handling with inverse operations #50][50]
- Merged [fix: scale ExUnits for batch update redeemers #52][52]
- Merged [feat: implement endToken (burn) tx builder #53][53]
- Closed [#34][i34], [#35][i35]
- Opened [#51][i51] — implement evaluateTx for precise ExUnits estimation

## Thursday 26th

### Bootstrap and module restructure (PV)

- Merged [feat: bootstrap CBOR file for fresh DB seeding #54][54] — seed checkpoint from bootstrap file on fresh DB
- Merged [refactor: restructure module hierarchy #56][56]
- Merged [chore: remove debug logging from e2e tests #57][57]
- Merged [Add just docs recipe #58][58]
- Merged [docs: deepen haddock across all 45 library modules #60][60]
- Merged [chore: align GHC warnings with cardano-utxo-csmt #61][61]

### Open work (PV)

- Opened [#55][i55] — persist token registry in RocksDB (replace IORef)
- Opened [#59][i59] — haddock: hyperlink Cardano dependency types and index in Hoogle

## Thursday 27th

### CageFollower and testing (PV)

Issues: [#37][i37], [#38][i38], [#63][i63]

- Merged [feat: dual N2C connections with CageFollower #62][62] — wire dual N2C connections with 10 column families, CageFollower coordinating UTxO index and cage state
- Merged [test: add property-based tests across all spec modules #64][64] — 35 new properties, test count 77 to 257
- Closed [#37][i37], [#38][i38], [#63][i63]

## Friday 28th

### Library integrations (PV)

- Merged [replace inline NodeClient with cardano-node-clients library #73][73] — deleted 6 modules (~780 lines)
- Merged [CageFlowSpec E2E with follower #75][75]
- Merged [replace local E2E harness with cardano-node-clients:devnet #76][76]
- Merged [unify cage and UTxO transaction runners via mapColumns #77][77]
- Merged [implement UTxO resolver for spend-based event detection #78][78]
- Merged [wire evaluateTx and replace hardcoded ExUnits #79][79]
- Closed [#70][i70], [#51][i51], [#74][i74], [#72][i72], [#71][i71], [#65][i65], [#45][i45]

[21]: https://github.com/paolino/cardano-mpfs-offchain/pull/21
[22]: https://github.com/paolino/cardano-mpfs-offchain/pull/22
[23]: https://github.com/paolino/cardano-mpfs-offchain/pull/23
[25]: https://github.com/paolino/cardano-mpfs-offchain/pull/25
[26]: https://github.com/paolino/cardano-mpfs-offchain/pull/26
[27]: https://github.com/paolino/cardano-mpfs-offchain/pull/27
[28]: https://github.com/paolino/cardano-mpfs-offchain/pull/28
[29]: https://github.com/paolino/cardano-mpfs-offchain/pull/29
[30]: https://github.com/paolino/cardano-mpfs-offchain/pull/30
[31]: https://github.com/paolino/cardano-mpfs-offchain/pull/31
[41]: https://github.com/paolino/cardano-mpfs-offchain/pull/41
[42]: https://github.com/paolino/cardano-mpfs-offchain/pull/42
[48]: https://github.com/paolino/cardano-mpfs-offchain/pull/48
[50]: https://github.com/paolino/cardano-mpfs-offchain/pull/50
[52]: https://github.com/paolino/cardano-mpfs-offchain/pull/52
[53]: https://github.com/paolino/cardano-mpfs-offchain/pull/53
[54]: https://github.com/paolino/cardano-mpfs-offchain/pull/54
[56]: https://github.com/paolino/cardano-mpfs-offchain/pull/56
[57]: https://github.com/paolino/cardano-mpfs-offchain/pull/57
[58]: https://github.com/paolino/cardano-mpfs-offchain/pull/58
[60]: https://github.com/paolino/cardano-mpfs-offchain/pull/60
[61]: https://github.com/paolino/cardano-mpfs-offchain/pull/61
[62]: https://github.com/paolino/cardano-mpfs-offchain/pull/62
[64]: https://github.com/paolino/cardano-mpfs-offchain/pull/64
[i24]: https://github.com/paolino/cardano-mpfs-offchain/issues/24
[i32]: https://github.com/paolino/cardano-mpfs-offchain/issues/32
[i33]: https://github.com/paolino/cardano-mpfs-offchain/issues/33
[i34]: https://github.com/paolino/cardano-mpfs-offchain/issues/34
[i35]: https://github.com/paolino/cardano-mpfs-offchain/issues/35
[i36]: https://github.com/paolino/cardano-mpfs-offchain/issues/36
[i37]: https://github.com/paolino/cardano-mpfs-offchain/issues/37
[i38]: https://github.com/paolino/cardano-mpfs-offchain/issues/38
[i39]: https://github.com/paolino/cardano-mpfs-offchain/issues/39
[i40]: https://github.com/paolino/cardano-mpfs-offchain/issues/40
[i43]: https://github.com/paolino/cardano-mpfs-offchain/issues/43
[i44]: https://github.com/paolino/cardano-mpfs-offchain/issues/44
[i45]: https://github.com/paolino/cardano-mpfs-offchain/issues/45
[i46]: https://github.com/paolino/cardano-mpfs-offchain/issues/46
[i47]: https://github.com/paolino/cardano-mpfs-offchain/issues/47
[i51]: https://github.com/paolino/cardano-mpfs-offchain/issues/51
[i55]: https://github.com/paolino/cardano-mpfs-offchain/issues/55
[i59]: https://github.com/paolino/cardano-mpfs-offchain/issues/59
[i63]: https://github.com/paolino/cardano-mpfs-offchain/issues/63
[i65]: https://github.com/paolino/cardano-mpfs-offchain/issues/65
[i66]: https://github.com/paolino/cardano-mpfs-offchain/issues/66
[i67]: https://github.com/paolino/cardano-mpfs-offchain/issues/67
[i68]: https://github.com/paolino/cardano-mpfs-offchain/issues/68
[i69]: https://github.com/paolino/cardano-mpfs-offchain/issues/69
[i70]: https://github.com/paolino/cardano-mpfs-offchain/issues/70
[i71]: https://github.com/paolino/cardano-mpfs-offchain/issues/71
[73]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/73
[75]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/75
[76]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/76
[77]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/77
[78]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/78
[79]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/79
[i72]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/72
[i74]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/74
