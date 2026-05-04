# Logbook — April 2026

## Thursday 2nd

### CI maintenance (PV)

Bumped GitHub Actions runners to Node.js 24 to keep the workflow surface current.

## Monday 6th

### Crash recovery harness adoption (PV)

Picked up the new `killDuring` primitive from cardano-node-clients and cardano-utxo-csmt, then
wired E2E crash-recovery tests into the offchain server. The harness lets us interrupt the
indexer mid-write and assert it heals on restart — first time the server has had explicit
crash coverage [#169][169].

## Tuesday 7th

### Faster cold-starts (PV)

Switched fresh databases to enter `InRestoration` instead of `InFollowing`, so the indexer
catches up via the bulk path rather than the slow steady-state loop. Cuts initial sync from
multi-day to ~70 minutes [#172][172].

## Wednesday 8th

### Bug sweep on production endpoints (PV)

Three production-grade fixes landed: `/status` was reporting `tip_slot: 0` because the
follower wasn't surfacing the chain tip; `update`/`retract` builds were hitting `PastHorizon`
because validity ranges weren't clipped; and the dead `Indexer` interface that no one calls
got removed. Filed a clutch of follow-ups on broken batch updates and proof-replay gaps
discovered in the process [#177][177].

## Thursday 9th

### Reject and request-update endpoints (PV)

Stale Phase-3 requests were locking ADA permanently with no recovery path. Added the missing
`reject` API endpoint (mirror of accept, but burns the request to refund the user) and a
`request-update` endpoint for in-place mutation. Closes the long-standing gap between the
on-chain Reject redeemer and the HTTP surface [#185][185].

## Friday 10th

### Retract format fix + swagger gate (PV)

`retract`'s `tx_id` field was being parsed as CBOR-encoded bytes when it should have been a
raw hash; users had been sending the right thing and getting "invalid". Fixed the parser,
regenerated swagger, and added a Nix check that fails CI if `swagger.json` drifts from the
servant types [#186][186].

## Sunday 12th

### Fair fee model + TxBuild refactor (PV)

Migrated request building to the TxBuild DSL and shipped the fair-fee model: when a request
is rejected, the protocol fee plus the fee burnt by the Reject tx are split proportionally
across the surviving requests instead of being absorbed by one. Decomposed `Update.hs` into
named phases, unified `Request.hs` into a single generic builder, extracted `computeRefund`
with property tests, and rewrote `Reject.hs` on top of the DSL. End-to-end fee conservation
finally holds [#193][193].

## Monday 13th

### Fee debugging + privacy design (PV)

Pinned cardano-node-clients to the `estimateMinFeeTx` fix, then traced ExUnits and serialized
tx bytes to chase a residual fee discrepancy. Separately, drafted the MPFS privacy layer
design: encrypted inner fact trees so submissions can be authenticated without revealing
content [#196][196].

## Tuesday 14th

### Fee remainder rule (PV)

Removed the `minCoinTxOut` bump (it was masking the real fee math) and changed the division
remainder to go to the first refund instead of being silently dropped. Closes out the
fair-fee story.

## Wednesday 15th

### Dependency bumps (PV)

Bumped cardano-node-clients twice (to `7a95704`, then `fdf6fe1`) and pulled cardano-mpfs-onchain
to main for the fair-fee model. Both production servers running clean.

## Thursday 16th

### Single source of on-chain types (PV)

Replaced the duplicated cardano-mpfs-cage dependency with cardano-mpfs-onchain — Core modules
are now re-exports rather than copies, so on-chain types only live in one place. Removed the
stale flake input and aligned the pin to upstream main [#202][202].

## Friday 17th

### Documentation overhaul + proof-carrying API kickoff (PV)

Cleaned up docs (replaced dependency table with a mermaid graph, fixed paolino→lambdasistemi
URLs, removed `result-docker` and `.claude/commands` from git), then drafted the spec and
plan for the **proof-carrying API** — every read and tx response carries the cryptographic
proof inline so clients can verify without trusting the server. Prioritized the client-side
read scenario as the first slice [#209][209].

## Saturday 18th

### Verification snapshot types + mpfs-client (PV)

Added the proof-bearing response model and exposed `utxo_root` on `/status`. Scaffolded the
new `cardano-mpfs-client` verifier package — pure-Haskell library that consumes server
responses and replays proofs. Propagated UTxO refs through the indexer interfaces so they
can show up in proof envelopes [#216][216] [#219][219].

## Sunday 19th

### Proof-bearing read endpoints (PV)

Made `GET /tokens/:id`, `/tokens/:id/facts/:key`, `/proofs/:key`, and
`/tokens/:id/requests` all proof-bearing. Wrote `ProofsSpec` E2E that verifies the proofs via
cardano-mpfs-client. Read-side trust-minimisation lands.

## Monday 20th

### Proof-bearing tx bundles (PV)

Switched TxBuilder to return `UnsignedTxBundle` — unsigned tx plus its proof envelope —
instead of a bare CBOR blob. Constitution updated to formalize the proving-centric
architecture: every server response is a proof-bearing claim [#220][220] [#222][222].

## Wednesday 22nd

### Per-endpoint proof envelopes (PV)

Defined per-endpoint proof envelope shapes for boot/request/retract/reject/end. Stood up
`Cardano.MPFS.Client.{Bundle,Verify}` as pure-Haskell response contracts and extended the E2E
suite to verify each tx endpoint via the new Verify DSL.

## Thursday 23rd

### Cryptographic CSMT + MPF replay (PV)

Specced out 178-crypto-proof-replay: instead of trusting the server's advertised root, the
client cryptographically replays CSMT inclusion + MPF read proofs and checks them against
its own root. Bumped haskell-mts to main (csmt-verify + mpf-write surface) and cardano-utxo-csmt
to match. Added `Phase4.Verify` Lean state machine with preservation theorems and wired the
replay into Client.Verify [#225][225].

## Friday 24th

### Forgery DSL + tutorial assertions (PV)

Added `Client.Verify.DSL` for tutorial-shaped E2E assertions, fixed a CSMT key-binding bug
(should be suffix match, not exact), built honest-fixture + forgery corpus unit coverage, and
wrote a path-based forgery DSL so E2E tests can mutate proof bundles in legible ways. Dropped
the `flipTrieRoot` forgery — devnet's `trie_read` may legitimately be empty [#229][229].

## Saturday 25th

### Bind proofs to transactions (PV)

Reject e2e now covers the proof response. Bound proof roles to tx inputs, mint/state outputs,
and redeemers — so the proof bundle can be checked structurally against the unsigned tx,
not just against advertised roots. Decoded encoded inline datums on the way through
[#235][235] [#236][236] [#237][237].

## Sunday 26th

### Typed HTTP wrappers (PV)

Derived `Cardano.MPFS.Client.Http` typed wrappers from the shared API so callers get a
proper Haskell surface instead of hand-built requests [#239][239].

## Tuesday 28th

### Split-validators adoption (spec 231) (PV)

Specced and started executing 231-split-validators-pr50: adopted upstream cardano-mpfs-onchain
PR #50 which splits the global state validator and the request validator. Dropped the Mint
redeemer entirely (no longer needed), added per-cage request addresses, split the query
contexts for Retract/Update/Reject so each only attaches the validators it actually uses,
introduced a Sweep entry point, exposed `POST /tx/sweep`, and taught the indexer to follow
N+1 addresses with atomic boot-time addition [#241][241].

## Wednesday 29th

### Split-validator gate + flake-app CI (PV)

Loaded split blueprint scripts into E2E, ran the recipe through Nix, and converted non-docker
CI gates to flake apps so they run without the Nix shell wrapper. Pin updated to upstream
main, handoff notes captured for the split-validator slice [#242][242].

## Thursday 30th

### Post-split proof redesign + Phase 4 ground work (PV)

Spec 243 lays out the **post-split proof redesign** — uniform proof-bearing shapes,
role-based write paths, completeness witnesses. Started the offchain side: emit
`UnsignedTxResponse` from `POST /tx/boot`, rewire e2e boot to `UnsignedTxResponse +
TrustedRoot`, add `verifyUnsignedTxResponse` against externally-supplied roots, scaffold
post-split UTxO types and the Lean inputs-only replay state machine. Two postmortems filed:
`Trie.lookup` returning the key-hash instead of the value, and the e2e gap that let it
through.

[165]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/165
[169]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/169
[172]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/172
[177]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/177
[185]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/185
[186]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/186
[193]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/193
[196]: https://github.com/lambdasistemi/cardano-mpfs-offchain/issues/196
[202]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/202
[209]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/209
[216]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/216
[219]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/219
[220]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/220
[222]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/222
[225]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/225
[229]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/229
[235]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/235
[236]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/236
[237]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/237
[239]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/239
[241]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/241
[242]: https://github.com/lambdasistemi/cardano-mpfs-offchain/pull/242
