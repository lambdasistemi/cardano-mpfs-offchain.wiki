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
- Opened [feat: complete Phase 4 — indexer, block processor, persistent backends #30][30]

[21]: https://github.com/paolino/cardano-mpfs-offchain/pull/21
[22]: https://github.com/paolino/cardano-mpfs-offchain/pull/22
[23]: https://github.com/paolino/cardano-mpfs-offchain/pull/23
[25]: https://github.com/paolino/cardano-mpfs-offchain/pull/25
[26]: https://github.com/paolino/cardano-mpfs-offchain/pull/26
[27]: https://github.com/paolino/cardano-mpfs-offchain/pull/27
[28]: https://github.com/paolino/cardano-mpfs-offchain/pull/28
[29]: https://github.com/paolino/cardano-mpfs-offchain/pull/29
[30]: https://github.com/paolino/cardano-mpfs-offchain/pull/30
[i24]: https://github.com/paolino/cardano-mpfs-offchain/issues/24
