# Changelog

## Unreleased

- **Engine vectors moved to `vitni-regime-2.1`**, which records the first generated token.
  Added a one-token vector. The regime-2 vector is kept, frozen.
- **Wrong answers now fail.** A regime mismatch was reported as `SKIPPED`, so an out-of-date
  engine still passed. Recorded tokens, weights hash and v1 digest are checked too.

## 0.3.1 — 2026-10-16

- **Engine vector re-pinned to `vitni-regime-2`.** The reference `model_digest` for the
  TinyLlama seed vector is now `7a2e28c9…41730` under regime `vitni-regime-2`; the frozen
  v1 digest `9c0754…f3b0f` is unchanged. The engine had moved from `vitni-regime-1` to
  `vitni-regime-2` (this run's v2 anchor went `ffebe862…` → `7a2e28c9…`) without the
  vector following, so the reproducer's regime check was rejecting the live engine and
  the vector silently reported `SKIPPED` instead of `1 reproduced`. Re-verified
  end-to-end against the `vitni-receipt` binary: `1 reproduced`.

## 0.3.0 — 2026-08-20

- **Engine vector updated to tier-1 v2.** The reference `model_digest` is now the v2
  anchor `ffebe862…9c88f` (binds regime `vitni-regime-1`); the frozen v1 digest
  `9c0754…f3b0f` is retained on the vector for pre-regime receipts. `domain_separator`
  is `vitnify-receipt v2`.
- **Fixed the engine reproducer** to match the real `vitni-receipt` binary: it invokes
  `--gguf/--prompt/--n/--model-id`, parses the JSON output, returns `model_digest`, and
  additionally requires the engine's reported `regime` to match the vector. Verified
  end-to-end against the binary — the v2 anchor reproduces (`1 reproduced`).

## 0.2.0 — 2026-08-20

Made receipt conformance implementation-independent.

- **Static receipt vectors** — the 16 receipt cases are now frozen as language-agnostic
  JSON in `vectors/receipts/` (wire bytes + expected verdict), with a schema doc. A
  verifier in any language can be tested against the same bytes; conformance no longer
  runs receipts through the Python API in process.
- **Adapters** — the runner feeds each vector to a pluggable adapter
  (`conformance/adapters/`, default `vitnify-py`); `python -m conformance --adapter <name>`
  selects one. Bring-your-own-verifier is the extension point.
- **Generator** — `tools/gen_receipt_vectors.py` builds the vectors from the reference
  implementation; the committed JSON, not the generator, is the corpus.

## 0.1.0 — 2026-08-20

Initial conformance kit.

- **Receipt conformance** — 16 cases against an installed implementation's verifier:
  12 forgery classes it must reject (R01–R12) and 4 valid receipts it must accept
  (A01–A04, including v1 back-compat, observe-only flagging, and hosted integrity-only).
- **Engine conformance** — reference model-computation digests in `vectors/engine.json`,
  seeded with the conformance anchor `9c0754…f3b0f` (TinyLlama-1.1B-Chat Q4_K_M). The
  reproducer runs when `VITNI_RECEIPT_BIN` + `VITNI_MODEL_DIR` are set, and skips
  (without failing) otherwise.
- **Runner** — `python -m conformance` reports both tiers and exits non-zero on any
  wrong verdict.
- **CI** — runs the kit against the published `vitnify` on every push and weekly, so a
  release drifting out of conformance fails a build.
