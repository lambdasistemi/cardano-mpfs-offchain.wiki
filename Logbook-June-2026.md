# Logbook — June 2026

> **Week of Jun 1** — Read-side completeness: proof-bearing fact enumeration and
> complete token list endpoints landed Monday–Tuesday, followed by verifyTokenState
> and verifyTokenFacts verifiers by Thursday. A SPA redesign opened Sunday makes the
> browser client a first-class consumer of the full read API.

## Monday 1st

### Proof-bearing read endpoints (PV)

- Opened [feat(305): proof-bearing read endpoints — enumerate facts + complete token list #306][306]

## Tuesday 2nd

### Proof-bearing read endpoints (PV)

- Merged [feat(305): proof-bearing read endpoints — enumerate facts + complete token list #306][306]

## Wednesday 3rd

### Read-side verifiers (PV)

- Opened [feat: read-side verifiers (verifyTokenState + verifyTokenFacts) #308][308]

## Thursday 4th

### Read-side verifiers (PV)

- Merged [feat: read-side verifiers (verifyTokenState + verifyTokenFacts) #308][308]

## Sunday 7th

### SPA redesign (PV)

- Opened [SPA on wasm cage reactor: hardening + redesign + #62 cutover #309][309]

> **Week of Jun 8** — The heaviest week of the project. Monday: SPA redesign merged,
> request verifier landed and fixed for a regression, CLI release opened. Tuesday: nine
> PRs covering atomicity, CLI release, proof-bearing read fixes, docs, retract error
> handling, a Plutus completeness-step-order repin, owner queries, and a slot-offset
> fix. Wednesday: error hardening, panics replaced with typed failures, release CI
> fixed. Thursday: Plutus fork repinned, verified read projections removed from the
> API, submit validation tightened, indexer chain-sync fixed. Friday: release token
> moved to org GitHub App.

## Monday 8th

### SPA redesign + request verifier (PV)

- Merged [SPA on wasm cage reactor: hardening + redesign + #62 cutover #309][309]
- Merged [feat: verifyTokenRequests — request-set completeness on /tokens/:id/requests #312][312]
- Merged [fix: restore verifyTokenRequests (regressed by reconcile 677ec55) #315][315]
- Opened [feat(cli): ship mpfs-cli release artifacts #314][314]
- Opened [Fix cage eval era history and SPA wasm perf #316][316]

## Tuesday 9th

### Atomicity, CLI release, fixes (PV)

- Merged [feat(cli): ship mpfs-cli release artifacts #314][314]
- Merged [Fix cage eval era history and SPA wasm perf #316][316]
- Merged [fix(http): read snapshot and completeness proof atomically #318][318]
- Merged [docs: refresh non-CLI system documentation #320][320]
- Merged [fix(retract): return client error for non-retractable facts #322][322]
- Merged [fix(deps): bump haskell-mts to CSMT completeness inclusion-step-order fix #323][323]
- Merged [feat(cli): support owner processing and verified queries #325][325]
- Merged [fix(update): derive update validTo as an in-horizon slot offset #326][326]
- Merged [fix: make proof-bearing reads atomic #328][328]

## Wednesday 10th

### Error hardening + docs + release CI (PV)

- Merged [docs(cli): record devnet lifecycle cast #329][329]
- Merged [fix(http): log uncaught Warp exceptions #330][330]
- Merged [fix(tx-builder): replace scoped panics with typed failures #336][336]
- Merged [fix(cage): make pure paths total #337][337]
- Merged [ci(release): unblock release-please PR checks #339][339]
- Merged [docs: dependency graph page #340][340]
- Merged [ci(release): fix linux mpfs-cli bundle (awk not found) #341][341]

## Thursday 11th

### Plutus fork repin + API refactor + indexer fix (PV)

- Merged [Repin plutus to fork 1.65.0.0-wasm32.1, drop local patch #344][344]
- Merged [refactor(api)!: remove verified read projections #347][347]
- Merged [feat(submit): reject non-MPFS transactions #349][349]
- Merged [build(nix): filter haskell/wasm source to stop spurious cache busting #351][351]
- Merged [SPA: decode witnessed tx_out via reactor #352][352]
- Merged [ci(docs): deploy docs only on main #354][354]
- Merged [fix(indexer): resume chain-sync at the tip, prune by k blocks #356][356]
- Opened [ci(release): mint homebrew-tap token from a GitHub App #357][357]

## Friday 12th

### Release token from App + docs (PV)

- Merged [ci(release): mint homebrew-tap token from a GitHub App (drop the stored PAT) #357][357]
- Opened [docs: align docs with current code, restructure README, add agent layer #358][358]

## Saturday 13th

### Shared ledger-wasm kernel (PV)

- Opened [cardano-mpfs-verify: consume shared cardano-ledger-wasm kernel #360][360]

> **Week of Jun 15** — The verifier switched to consuming the shared
> cardano-ledger-wasm kernel, reducing duplication across the ecosystem. Darwin
> release token work opened at the weekend, aligning the macOS release path with the
> Linux App-token approach from last week.

## Saturday 20th

### Shared ledger-wasm kernel (PV)

- Merged [cardano-mpfs-verify: consume shared cardano-ledger-wasm kernel #360][360]

## Sunday 21st

### Darwin release token (PV)

- Opened [chore(ci): mint homebrew-tap token from CI App in darwin-release #363][363]

> **Week of Jun 22** — CI token plumbing completed: both the darwin-release and the
> main release.yml now use the org CI App for the homebrew tap token. The neutral CSMT
> verifier WASM landed Friday — browser consumers such as mpfs-browser can now verify
> CSMT state independently without bundling the full MPFS server logic. The week closed
> on Saturday by retiring the legacy PureScript SPA and its Playwright e2e wiring,
> clearing the path for the wasm cage-reactor browser client.

## Monday 22nd

### Darwin release token (PV)

- Merged [chore(ci): mint homebrew-tap token from CI App in darwin-release #363][363]
- Merged [chore(ci): use org CI_APP creds for tap mint in release.yml #371][371]

## Friday 26th

### Neutral CSMT verifier WASM (PV)

- Merged [feat(wasm): expose neutral csmt verifier wasm #374][374]

## Saturday 27th

### Retire legacy MPFS SPA (PV)

- Merged [chore(spa): retire legacy mpfs spa #376][376]

> **Week of Jun 29** — Browser-client enablement continued: the reactor gained
> read-side verify ops and the HTTP API enabled CORS, so browsers can call it directly.
> The cage-helper picked up a WASM cross-target, extending the reactor infrastructure
> toward the browser. The larger thread was the onchain staking-script bump — wiring
> cfgStakeScript and registering the cage staking credential — which needed several days
> of e2e stabilisation around indexer and node-confirmation timing before it merged.

## Tuesday 30th

### Read-side reactor ops + CORS (PV)

- Merged [Expose read-side verify ops in the reactor #381][381]
- Merged [Enable CORS on the MPFS HTTP API #384][384]

### Onchain staking-script bump (PV)

- Opened [feat(#378): bump onchain to staking-script release, wire cfgStakeScript #382][382]

[306]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/306
[308]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/308
[309]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/309
[312]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/312
[314]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/314
[315]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/315
[316]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/316
[318]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/318
[320]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/320
[322]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/322
[323]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/323
[325]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/325
[326]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/326
[328]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/328
[329]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/329
[330]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/330
[336]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/336
[337]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/337
[339]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/339
[340]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/340
[341]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/341
[344]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/344
[347]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/347
[349]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/349
[351]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/351
[352]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/352
[354]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/354
[356]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/356
[357]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/357
[358]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/358
[360]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/360
[363]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/363
[371]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/371
[374]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/374
[376]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/376
[381]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/381
[382]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/382
[384]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/384
