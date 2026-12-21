# tigr_tokenizer

## Package install

```sh
daomai install tigr_charset-0.2.1 tigr_tokenizer-0.1.0
```

Use DaoMai 0.2.36 for the verified source and native x64 smoke checks. Set
DAOMAI_GITHUB_AUTH to a GitHub Authorization header for the private packages.

Optional adapters use the explicitly documented sibling source checkouts.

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
`modules/charset/` for source-checkout tests. Installed consumers use the versioned dependency.

Run the tests from the repo root:

```sh
daomai run --strict --path . --path modules tests/test_tokenizer.tg
```

If DaoMai cannot locate runtime support files such as `rt/exc.tg`,
add `--path` with the installation directory of the matching DaoMai runtime.

`load` and `load_text` raise `tokenizer.TokenizerError` for malformed metadata
or a vocabulary that exceeds its slot budget. Use `load` for trusted local
fixture files. For untrusted input, use the optional native reader below or
bound the number of bytes before reading and decoding them for `load_text`.

Before using metadata with a model, match the tokenizer format/version, the
normalization policy, exact metadata bytes/digest and the model revision.
Identify a pairing with token-ID and UTF-8 span fixtures. The local test
fixtures cover this custom tokenizer format. They establish no parity with a
pretrained model's external tokenizer.

## Optional native bounded file reader

```tigr
from tokenizer.native_fileio import load_bounded

tok = load_bounded("vocab.json", 1048576)
```

`load_bounded` checks the regular file's size before reading and reads at most
that many bytes. It rejects files exceeding the caller's byte cap or 32 MiB,
size changes detected during the read, invalid UTF-8 and malformed metadata.
It raises `TokenizerError` for those checks and propagates filesystem errors.
The caller owns path selection and model digest verification.

The native adapter uses the `tigr_fs` source checkout (`4fe13b9` in the local
gate). Windows x64 uses `tigr_win32` as well (`90d8acd` in the local gate).
For Linux x64, select `--features tokenizer-linux`. Import the submodule from
a native build to use the adapter. The base import still works in
`daomai run` with the vendored `charset`.

With `work/` available for test artifacts, run the platform's commands from
the checkout:

```sh
daomai build tests/test_native_fileio.tg --strict --path . --path modules --path ../tigr_fs --path ../tigr_win32 --target windows-x64 -o work/tokenizer-native-win.exe
work\tokenizer-native-win.exe --scratch work/tokenizer-native-win.json

daomai build tests/test_native_fileio.tg --strict --path . --path modules --path ../tigr_fs --features tokenizer-linux --target linux-x64 -o work/tokenizer-native-linux
./work/tokenizer-native-linux --scratch work/tokenizer-native-linux.json
```
