# vitnify/conformance

[![CI](https://github.com/vitnify/conformance/actions/workflows/ci.yml/badge.svg)](https://github.com/vitnify/conformance/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**The executable definition of a conformant vitnify receipt.** Point it at an
implementation; it tells you whether that implementation reproduces the reference
vectors and rejects the forgeries.

A vitnify receipt makes two claims: *this computation happened* (a deterministic
model-computation digest) and *this run was contained and unaltered* (a signed,
capability-checked event log). An implementation is **conformant** only if it does
both the way this kit specifies — so a receipt one tool issues means the same thing
to a tool built by someone else. This repo is that specification, in runnable form.

```
git clone https://github.com/vitnify/conformance && cd conformance
pip install vitnify      # the reference implementation under test (from PyPI)
python -m conformance    # runs from this repo; there is no 'conformance' PyPI package
```

```
RECEIPT CONFORMANCE  (forgeries rejected, valid receipts accepted)
  [PASS] R01  must reject  reject: unsigned receipt
  ...
  [PASS] A04  must accept  accept: hosted integrity-only
  → 16/16 receipt cases as specified

ENGINE CONFORMANCE  (reference model-computation digests reproduced bit-for-bit)
  [SKIP] tinyllama-1.1b-chat-q4km-once-upon-a-time-20
  ...
  → 0 reproduced, 3 skipped of 3 vectors

CONFORMANT — implementation matches the vitnify-receipt corpus.
```

Exit code is `0` iff every receipt case gets the specified verdict and no engine
vector is reproduced *wrong*. A skipped engine vector (binary/model absent) is
unproven, not failed.

## Two tiers, mirroring the receipt

### Receipt conformance — [`vectors/receipts/`](vectors/receipts/) + [`conformance/receipt.py`](conformance/receipt.py)
Static, **language-agnostic JSON vectors** — frozen receipt wire bytes plus the verdict
a conformant verifier must return. The runner feeds each vector to an *adapter*; the
default ([`conformance/adapters/vitnify_py.py`](conformance/adapters/vitnify_py.py))
wraps the Python `vitnify` verifier, and the vectors are just bytes, so a verifier in
any language can be tested against the same corpus (see
[`vectors/receipts/README.md`](vectors/receipts/README.md)).

Two sets of cases a conformant *verifier* must handle:

- **Reject (R01–R12)** — the forgery classes. Unsigned or keyless-HMAC receipts, an
  ungranted tool, an edited / deleted / reordered event, an edited model digest, a
  tampered chain pointer, a backdated timestamp, a decision-string or relabelled-kind
  evasion, and an attacker re-sign against a pinned key. Each must come back `ok=false`.
- **Accept (A01–A04)** — the receipts a verifier must *not* wrongly reject: an honest
  enforced receipt, a valid older-format (v1) receipt, an observe-only receipt (accepted
  but flagged `containment_enforced=false`), and a hosted integrity-only receipt.

This is the negative *and* positive space of "what a verifier does" — a forgery filter
that also rejects honest receipts is not conformant.

### Engine conformance — [`conformance/engine.py`](conformance/engine.py) · [`vectors/engine.json`](vectors/engine.json)
The reference model-computation digests. A conformant engine must reproduce each
`model_digest` **bit-for-bit on any CPU vendor or instruction set** — that
cross-hardware determinism is the whole tier-1 claim. Reproduction needs the engine
binary and weights, so it is opt-in:

```
VITNI_RECEIPT_BIN=/path/to/vitni-receipt \
VITNI_MODEL_DIR=/path/to/gguf/models \
python -m conformance
```

All vectors use TinyLlama-1.1B-Chat Q4_K_M and the prompt `"Once upon a time,"`:

- **20 tokens, `vitni-regime-2.1`:** `e4b18429…1fac6`
- **1 token, `vitni-regime-2.1`:** `387fd950…e8cea6`. Checks that the first generated token
  is recorded.
- **20 tokens, `vitni-regime-2` (frozen):** `7a2e28c9…41730`. Regime-2 left that token out.
  Kept so old receipts stay checkable; the engine is asked for it with `--regime`.

Without the binary and model, vectors are `SKIPPED`. An engine that answers with the wrong
regime, tokens, weights or digest **fails**. One that refuses a regime is skipped.

## Testing a verifier in another language

The receipt vectors are plain JSON, so nothing ties conformance to Python. Point your
verifier at [`vectors/receipts/`](vectors/receipts/): for each entry in `index.json`,
reconstruct a receipt and event log from the `certificate`/`log` bytes (BLAKE3;
rebuild the signed body from the receipt's own `v`), verify, and assert the verdict
equals `expect.ok` with every `expect.flags` entry matching. Either write a runner in
your language or add a Python adapter in [`conformance/adapters/`](conformance/adapters/)
and run `python -m conformance --adapter <name>`. Full schema:
[`vectors/receipts/README.md`](vectors/receipts/README.md).

## Adding to the corpus

- **A new forgery class** — add a builder and a `("Rnn", …)` row to `CASES` in
  [`tools/gen_receipt_vectors.py`](tools/gen_receipt_vectors.py), then
  `python tools/gen_receipt_vectors.py` to freeze it into `vectors/receipts/` and commit.
  A receipt that survives it today is a finding; a receipt that survives it after is a
  regression.
- **A new determinism vector** — add an entry to [`vectors/engine.json`](vectors/engine.json)
  with the model, prompt tokens, `n_new`, and the reproduced `model_digest`.

Regenerating rotates the keys/nonces/timestamps baked into the vectors (the bytes
change, the verdicts do not) — so regenerate deliberately, then commit the result.

## Specification

The normative format is the [vitnify-receipt spec](https://github.com/vitnify/vitnify-receipt-spec).
This kit is the spec's conformance suite: when the spec and this kit disagree, that is a
bug in one of them — open an issue.

## License

Apache-2.0. The reference vectors and probe definitions are meant to be copied,
re-run, and extended.
