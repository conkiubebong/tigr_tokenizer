# tokenizer module map

Import name: `tokenizer`

| File | Contents | Origin |
|------|----------|--------|
| `__init__.tg` | Public API: `load`, `load_text`, `encode`, `decode`, UTF-8 offset helper | Original, this module |
| `_bpe.tg` | `Tokenizer` class, `EncodeResult` class, BPE merge loop, metadata loader | Original, this module |
| `_vocabjson.tg` | Minimal strict-subset JSON reader for the vocab/merge file format | Original, this module |
| `docs/` | User documentation | Original, this module |

This module vendors a verbatim copy of `tigr_charset` v0.2.1's `charset/`
package (MIT/Apache-2.0, port of Mozilla's `encoding_rs`) under
`modules/charset/` for UTF-8 encode/decode, because the F03 task scope
forbade running `daomai install`. That copy is **not** original code of this
module - see `E:\github\tigr_charset\charset\LICENSE-MIT`,
`LICENSE-APACHE` and `LICENSE-UPSTREAM`, copied alongside it.

## Public API

```tigr
import tokenizer

tok = tokenizer.load("path/to/vocab.json")      # -> Tokenizer
tok = tokenizer.load_text(json_text)             # -> Tokenizer

result = tokenizer.encode(tok, text)              # -> EncodeResult
result.ids                                        # list[int] token ids
result.starts                                     # list[int] UTF-8 byte start per token
result.ends                                       # list[int] UTF-8 byte end per token (exclusive)

text_back = tokenizer.decode(tok, result.ids)     # -> str
```

See `docs/vocab-format.md` for the vocab/merge JSON file format and
`docs/README.md` for the documented scope and limitations.
