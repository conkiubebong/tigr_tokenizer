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

- `version` (string, required): format/compatibility version of this
  specific vocab file. `tokenizer.Tokenizer.version` exposes it verbatim;
  this module does not itself reject a mismatched version - callers that
  need strict version pinning should compare it themselves.
- `normalization` (string, required): the normalization policy that was
  applied to the *training corpus* before building this vocab (e.g. `"none"`,
  `"nfc"`). This module does **not** normalize input text at encode time; it
  only records and exposes the declared policy (`tok.normalization`) so a
  caller can verify its own input was normalized the same way. There is no
  Unicode normalization implementation in this module itself.
- `unk_token` (string, required): the literal token text used when a symbol
  is not in `vocab`. Must itself be a key in `vocab`, or `unk_id` defaults to
  `0`.
- `max_tokens` (int, optional, default `0`): a declared upper bound on vocab
  size. **Not enforced by the loader in this MVP** - it is stored on
  `tok.max_tokens` for a caller (or a future loader revision) to check. This
  is a documented limitation, not a silent correctness claim.
- `vocab` (object, required): token text -> non-negative integer id. Ids
  need not be contiguous, but `tokenizer.load`/`load_text` builds an
  `id_to_token` table sized to `max(ids) + 1`; any id gap is filled with an
  empty-string placeholder that is never produced by `encode` (only reachable
  via an adversarial/malformed vocab file, not through normal use).
- `merges` (array of 2-element string arrays, optional): ordered BPE merge
  rules, highest priority first (index 0 merges before index 1, etc.), same
  convention as GPT-2/RoBERTa-style `merges.txt` but expressed as JSON pairs
  instead of whitespace-separated lines.

## What this module does NOT do

- No training: this file must already exist (hand-written, or produced by
  something else). There is no vocabulary-learning code here.
- No byte-level BPE: the merge unit is one Unicode codepoint (one Tigr `str`
  character), not one raw byte. A vocab entry that is not valid as a
  sequence of whole codepoints cannot be represented.
- No general JSON support: `tokenizer/_vocabjson.tg` is a minimal reader for
  exactly this file's shape (flat string/int scalars, one string->int
  object, one array-of-pairs array). It is not a JSON library.
