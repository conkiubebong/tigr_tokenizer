# tigr_tokenizer usage

```tigr
import tokenizer

tok = tokenizer.load("path/to/vocab.json")       # from a file
tok = tokenizer.load_text(json_string)            # from an in-memory string

result = tokenizer.encode(tok, "some text")
# result.ids    : list[int]            token ids
# result.starts : list[int]            UTF-8 byte offset (inclusive) per token
# result.ends   : list[int]            UTF-8 byte offset (exclusive) per token

text_back = tokenizer.decode(tok, result.ids)
```

`tok.version`, `tok.normalization`, `tok.unk_token`, `tok.unk_id`,
`tok.max_tokens` and `tok.vocab_size()` expose the loaded metadata.

See `vocab-format.md` for the file format this module reads, and the module
docstrings in `tokenizer/_bpe.tg` for the exact BPE/pretokenization algorithm
and its documented limitations (codepoint-level, not byte-level BPE; no
vocabulary training).

## Error handling conventions

- `tokenizer.decode` never fails: an id outside `[0, vocab_size)`, including
  negative ids, decodes to `tok.unk_token`'s text instead of raising or
  crashing.
- `tokenizer.encode` never fails: any codepoint/merged symbol absent from
  the vocabulary is assigned `tok.unk_id`. This is lossy on decode (the
  original text for that span cannot be recovered from `tok.unk_token`
  alone) - this is standard BPE/unk behavior, not a bug.
- There is no `raise`/`try` convention used here (matching the rest of the
  ecosystem's documented compiler gaps); callers check return values.
