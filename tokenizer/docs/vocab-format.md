# tigr_tokenizer vocab/merge file format

This is a format **defined by this module**, not a port of any specific
external tokenizer file (not HuggingFace `tokenizer.json`, not
sentencepiece, not tiktoken). No compatibility with those formats is
claimed or tested here.

```json
{
  "version": "tigr_tokenizer.vocab.v1",
  "normalization": "none",
  "unk_token": "<unk>",
  "max_tokens": 64,
  "vocab": {
    "<unk>": 0,
    "a": 1,
    "b": 2,
    "ab": 3
  },
  "merges": [
    ["a", "b"]
  ]
}
```

Fields:

- `version` (string, default empty): format/compatibility version of this
  specific vocab file. `tokenizer.Tokenizer.version` exposes it verbatim;
  this module does not itself reject a mismatched version - callers that
  need strict version pinning should compare it themselves.
- `normalization` (string, default `"none"`): the normalization policy that was
  applied to the *training corpus* before building this vocab (e.g. `"none"`,
  `"nfc"`). This module does **not** normalize input text at encode time; it
  only records and exposes the declared policy (`tok.normalization`) so a
  caller can verify its own input was normalized the same way. There is no
  Unicode normalization implementation in this module itself.
- `unk_token` (string, default `"<unk>"`): the literal token text used when a symbol
  is not in `vocab`. Must itself be a key in `vocab`, or `unk_id` defaults to
  `0`.
- `max_tokens` (int, optional, default `0`): maximum number of ID slots,
  including gaps. Each ID must be less than the limit. A zero value uses
  the default limit of 262144 slots. This field bounds vocabulary size,
  while callers set request token budgets separately.
- `vocab` (object, required): unique nonempty token strings mapped to unique
  non-negative integer IDs. IDs can be sparse. The ID table has
  `max(ids) + 1` slots and an unused in-range slot decodes to an empty string.
- `merges` (array of 2-element string arrays, optional): ordered BPE merge
  rules, highest priority first (index 0 merges before index 1, etc.), same
  convention as GPT-2/RoBERTa-style `merges.txt` but expressed as JSON pairs
  instead of whitespace-separated lines. Pairs must be unique and each
  symbol must be nonempty without U+0001, the internal pair separator.

The loader checks the top-level fields, rejects duplicate keys and invalid
syntax, and consumes the whole JSON object. It accepts up to 8388608
codepoints of metadata, 4096 source codepoints per JSON string and 262144
merge rules. A malformed or over-limit document raises `TokenizerError`.
The file convenience API reads the whole file before parsing. For untrusted
metadata, use [the optional native reader](../../README.md#optional-native-bounded-file-reader)
or bound raw file I/O before passing decoded input to `load_text`.

## What this module does NOT do

- No training: this file must already exist (hand-written, or produced by
  something else). There is no vocabulary-learning code here.
- No byte-level BPE: the merge unit is one Unicode codepoint (one Tigr `str`
  character), not one raw byte. A vocab entry that is not valid as a
  sequence of whole codepoints cannot be represented.
- No general JSON support: `tokenizer/_vocabjson.tg` is a minimal reader for
  exactly this file's shape (flat string/int scalars, one string->int
  object, one array-of-pairs array). It is not a JSON library.
