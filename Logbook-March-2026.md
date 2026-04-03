# Logbook — March 2026

## Saturday 1st

### Property tests and persistence (PV)

- Merged [property-based validity tests for TxBuilder.Real #81][81] — replaced hardcoded minUTxO with requestLockedAda, 43 new tests
- Merged [regression test for tight refund minUTxO #82][82]
- Merged [persist trie registry in RocksDB #84][84] — token visibility survives DB restarts
- Closed [#80][i80], [#47][i47], [#55][i55]

## Sunday 2nd

### MTS integration (PV)

- Merged [replace local MPF with haskell-mts:mpf #89][89] — deleted local merkle-patricia-forestry package
- Merged [fix unit tests inside nix develop for MPFS_BLUEPRINT env var #90][90]
- Closed [#86][i86], [#83][i83], [#85][i85], [#46][i46]

## Monday 3rd

### Atomic transactions (PV)

- Merged [one block = one DB transaction #94][94] — single atomic RocksDB write batch
- Merged [property-based pipeline and detection tests for FollowerSpec #95][95]
- Merged [remove non-atomic IO rollback variants #96][96]
- Closed [#91][i91], [#44][i44], [#93][i93]

## Tuesday 4th

### Rollbacks integration (PV)

- Merged [unit tests for detectCageEvents edge cases and field roundtrips #97][97]
- Merged [integrate mts:rollbacks into cage indexer #101][101]
- Closed [#68][i68], [#99][i99], [#98][i98], [#43][i43]

## Wednesday 5th

### Structured logging (PV)

- Merged [replace nullTracer with structured logging #100][100] — AppTrace sum type, jsonLinesTracer

## Tuesday 10th

### Org migration (PV)

- Switched CI to NixOS runners with cachix-action
- Updated all source-repository-package deps to lambdasistemi org

## Wednesday 11th

### CI (PV)

- Merged [switch CI to NixOS runners #103][103]
- Merged [switch CI to NixOS self-hosted runners #105][105]
- Opened [#104][i104] — transfer repo to cardano-foundation org

## Thursday 12th

### Bug fixes and HTTP API (PV)

- Merged [update org references from paolino to lambdasistemi #106][106]
- Merged [fix trie IO layer key format mismatch #110][110] — HexKey prefix in IO layer
- Opened [add HTTP API layer for external clients #108][108]
- Opened [#107][i107] — add CORS support for browser dApp frontends
- Closed [#102][i102], [#109][i109]

## Friday 13th

### Split-mode CageFollower (PV)

- Merged [KVOnly/Full split-mode for CageFollower #114][114] — phase-aware CSMTOps, journal column family
- Opened [#115][i115] — read network params from shelley-genesis.json
- Opened [#116][i116] — inline genesis UTxO bootstrap from genesis files
- Opened [#112][i112], [#113][i113]

## Sunday 16th

### HTTP API and devnet server (PV)

- Merged [add mpfs-devnet-server executable #123][123]
- Merged [add mpfs-serve executable and Nix docker image #137][137]
- Merged [use cardano-node-clients devnet-genesis flake input #134][134]
- Merged [lock cardano-node via cardano-node-clients follows #135][135]
- Merged [add cardano-mpfs-cage as flake input via onchain follows #130][130]

## Monday 17th

### CSMT HTTP endpoints (PV)

- Merged [expose CSMT UTxO proofs and TxIn resolution in HTTP API #138][138]
- Closed [#140][i140]

## Tuesday 18th

### MTS integration (PV)

- Merged [use Ops GADT from MTS via mkCSMTKVOnlyOps #142][142]

## Wednesday 19th

### Metrics and observability (PV)

- Merged [integrate CSMT metrics pipeline and /metrics endpoint #147][147]
- Merged [add mpfs-tx-vectors CBOR test vector generator #149][149]
- Merged [bump cardano-utxo-csmt and haskell-mts #146][146]
- Merged [bump cardano-utxo-csmt for hashed address prefix #144][144]
- Closed [#141][i141], [#150][i150], [#151][i151]

## Thursday 27th

### Runner migration and CI (PV)

- Merged [migrate to chain-follower Backend/Runner API #154][154]
- Merged [add mpfs-inspect-db executable #152][152]
- Merged [bump cardano-utxo-csmt to latest main #161][161]
- Merged [initialize Spec Kit with project constitution #159][159]
- Merged [add build gate job #158][158]
- Merged [add wget to Docker image for health checks #157][157]
- Closed [#153][i153], [#156][i156], [#160][i160], [#67][i67]

## Sunday 30th

### Push-based await and Darwin CI (PV)

- Merged [replace polling with push-based await in txAwaitHandler #164][164]
- Merged [add Darwin release workflow for mpfs-serve #162][162]
- Closed [#163][i163]

[81]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/81
[82]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/82
[84]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/84
[89]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/89
[90]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/90
[94]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/94
[95]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/95
[96]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/96
[97]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/97
[100]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/100
[101]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/101
[103]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/103
[105]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/105
[106]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/106
[108]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/108
[110]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/110
[114]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/114
[123]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/123
[130]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/130
[134]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/134
[135]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/135
[137]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/137
[138]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/138
[142]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/142
[144]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/144
[146]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/146
[147]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/147
[149]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/149
[152]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/152
[154]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/154
[157]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/157
[158]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/158
[159]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/159
[161]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/161
[162]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/162
[164]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/164
[i43]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/43
[i44]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/44
[i46]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/46
[i47]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/47
[i55]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/55
[i68]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/68
[i80]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/80
[i83]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/83
[i85]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/85
[i86]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/86
[i91]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/91
[i93]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/93
[i98]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/98
[i99]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/99
[i102]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/102
[i104]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/104
[i107]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/107
[i109]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/109
[i112]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/112
[i113]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/113
[i115]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/115
[i116]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/116
