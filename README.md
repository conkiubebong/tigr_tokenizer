# tigr_tokenizer

**Status: local development only (F03 task, TigrAI/TANN blueprint wave P1).
Not released. No GitHub repo, no `daomai install`, no tag/zip/SHA256.**

Codepoint-level BPE tokenizer MVP for Tigr: read vocab/merge metadata from a
simple documented JSON file, encode text to token ids with exact UTF-8
byte-offset spans into the original text, decode ids back to text, and
handle unknown tokens and out-of-range ("overflow") ids without crashing.

```tigr
import tokenizer

tok = tokenizer.load("tests/fixtures/mixed_vi_en.vocab.json")
result = tokenizer.encode(tok, "Xin ch\u00e0o, world!")
text_back = tokenizer.decode(tok, result.ids)
```

See `tokenizer/MODULE_MAP.md` for the file layout and `tokenizer/docs/` for
the vocab file format and documented scope/limitations. This module vendors
a verbatim copy of `tigr_charset` v0.2.1 (MIT/Apache-2.0) under
`modules/charset/` for UTF-8 codec reuse; it is not daomai-installed.

Run the tests from the repo root:

```sh
daomai run --strict --path . --path modules tests/test_tokenizer.tg
```

If DaoMai cannot locate runtime support files such as `rt/exc.tg`,
add `--path` with the installation directory of the matching DaoMai runtime.

`load` and `load_text` raise `tokenizer.TokenizerError` for malformed metadata
or a vocabulary that exceeds its slot budget. Use `load` for trusted local
fixture files. For untrusted input, bound the number of bytes before reading
and decoding them, then pass the decoded text to `load_text`.

Before using metadata with a model, match the tokenizer format/version, the
normalization policy, exact metadata bytes/digest and the model revision.
Identify a pairing with token-ID and UTF-8 span fixtures. The local test
fixtures cover this custom tokenizer format. They establish no parity with a
pretrained model's external tokenizer.
