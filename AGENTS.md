# Tosser Project Guide

## Project Overview

Tosser moves files between a computer and a phone on the same network. When
it runs, it starts a web server and prints a QR code in the terminal that
encodes the server's URL. Scanning the code opens the URL in the phone's
browser. Tosser is written in Wattle, a Lisp with Clojure-like syntax that
runs on a Zig rewrite of the Janet virtual machine. The executable is
`tosser`.

Tosser has two modes:

- `tosser send FILE` serves `FILE` as a download.
- `tosser receive [DIR]` serves a page with a file picker that accepts
  several files. The browser uploads the files and Tosser saves them in
  `DIR`, which defaults to the current directory.

Tosser exits after one transfer completes.

## Directory Structure

```
tosser/
├── lib/
│   ├── cli.wattle       # Command line (Gum's Argy-Bargy port), settings, `main`
│   ├── address.wattle   # The LAN address and the URL with its token
│   ├── qr.wattle        # QR encoder: segments, Reed-Solomon, placement, masks
│   ├── render.wattle    # Draws a QR matrix in the terminal
│   ├── server.wattle    # HTTP: reading requests, limits, routing, responses
│   ├── multipart.wattle # Streaming multipart/form-data parser
│   ├── files.wattle     # Safe file names and the ` (n)` suffix
│   ├── page.wattle      # HTML for the upload page and the result pages
│   └── version.wattle   # Version label, fixed at compile time
├── test/
│   ├── address.wattle     # Tokens, URLs and the LAN address
│   ├── cli.wattle         # Sizes and settings from options
│   ├── qr.wattle          # Code words, error correction, masks, whole symbols
│   ├── render.wattle      # Quiet zone, half blocks and colours
│   ├── multipart.wattle   # Parsing, including bodies split at every offset
│   ├── files.wattle       # Names, refusals, suffixes and digests
│   ├── server.wattle      # Routing and transfers over a socket
│   └── executable.wattle  # Runs zig-out/bin/tosser, both modes end to end
├── res/
│   ├── fixtures/          # Trees and reference data the tests use
│   │   └── qr/            # Expected matrices from macOS Core Image
│   ├── helpers/
│   │   └── util.wattle    # Copies a fixture to tmp/test/ (imported as `h`)
│   ├── images/
│   │   └── send.png       # The README's picture of `tosser s hello_world`
│   └── tools/
│       └── version.wattle # Sets the version (release tooling)
├── man/man1/
│   ├── tosser.1.predoc  # Man page source (Predoc)
│   └── tosser.1         # Generated man page (committed)
├── deps/gum/            # Vendored with `wattle gum args test`
├── .github/workflows/
│   ├── test.yml         # Builds Wattle, builds Tosser, runs the tests
│   └── release.yml      # Builds release archives and drafts a GitHub release
├── .gitattributes       # GitHub shows *.wattle as Clojure; deps/ is vendored
├── info.edn             # Project and build declaration
├── README.md            # Building, installing and using; the help text
├── LICENSE              # MIT
├── CHANGELOG.md         # Changes by release, with an Unreleased section
└── RELEASING.md         # Steps for making a release
```

## Address and URL

The LAN address comes from opening a `:datagram` socket with `net/connect`
to an address outside the network (`192.0.2.1`, a documentation address)
and reading `net/localname`. A datagram connect sends nothing; it only picks
the interface the OS would route through. `--host` overrides the result,
which matters on machines with several interfaces (a VPN, for example).

The server listens on `--host` (by default every interface, `0.0.0.0`) and
on `--port` (by default 0, so the OS picks a free port, which is read back
with `net/localname` on the listener).

The URL is `http://ADDRESS:PORT/TOKEN`. The token is 16 bytes from
`os/cryptorand` written as lowercase hex. Print the URL under the QR code as
well, for typing in by hand.

## QR Codes

`lib/qr.wattle` is written for this project; do not add a dependency for
it. It encodes bytes in byte mode at error correction level M, choosing the
smallest version (1–40) that fits, and returns the matrix as a vector of
rows of booleans (true is dark). The steps follow ISO/IEC 18004:

1. Mode indicator, character count and data, a terminator, padding to a
   byte and the pad bytes `0xEC` and `0x11`.
2. Splitting into blocks and computing Reed-Solomon error correction code
   words over GF(256) with the polynomial `0x11D`, then interleaving.
3. Placing finder, separator, timing, alignment and dark modules, and the
   version information for version 7 and above.
4. Placing the data in the zigzag order, trying all eight masks and keeping
   the one with the lowest penalty, then writing the format information.

The only tables are the error correction code words per block and the
number of blocks for each version. Everything else (code word counts,
capacities, block lengths, alignment positions) is computed from the
version, and the tests check the results against the standard's tables.

Each file in `res/fixtures/qr/` holds an input on its first line and the
matrix that macOS Core Image's `CIQRCodeGenerator` produces for it at level
M after that, one row of `0` and `1` per line. Inputs use only lower case
letters and punctuation, since Core Image chooses alphanumeric or numeric
mode for other text. Core Image does not always pick the mask with the
lowest penalty as `qr/penalty` scores it, so a fixture is only kept when
the two agree; both choices decode.

`lib/render.wattle` draws two rows of modules per line with a quiet zone of
two modules (`:quiet-zone` changes it). The standard asks for four, but two
scans on phones and takes less of the terminal. `render/ansi` draws each pair as `▀` with the upper module as
the foreground colour and the lower as the background (black for dark,
bright white for light), so the code scans on terminals with dark
backgrounds. `render/plain` uses `▀`, `▄`, `█` and spaces with no colours,
and `:invert` for light text on a dark background.

## Requests

Every path other than `/TOKEN` gets a 404 with no detail, so a caller
without the token learns nothing. A request is refused on its head (path,
method and length) before its body is read. The token is compared with
`crypto/equal?`.

- **Send:** `GET /TOKEN` answers with the file, a `Content-Length`, and
  `Content-Disposition: attachment` carrying the file's base name (with the
  `filename*` UTF-8 form). The file is written to the socket in chunks, not
  read into memory.
- **Receive:** `GET /TOKEN` answers with the upload page, and `POST /TOKEN`
  takes a `multipart/form-data` body. The body is parsed as it arrives and
  each part is written to its file as it is parsed, so a large upload is
  never held in memory. A body larger than `--limit` is refused; parts
  already being written for that request are removed.

`server/start` returns the listener and a `:done` channel. The handler
gives the channel the result of the first transfer to complete: a send
whose body was written in full, or an upload that saved at least one file.
The CLI takes from the channel, closes the server and exits. Only one
transfer runs at a time (a second gets 503), and none starts after one has
completed. A failed transfer (a closed connection, a timeout, a malformed
body) removes the files it saved and lets another start.

Each step returns a reply map (`:status`, `:body`, `:type`, and `:reason`
for the server's stderr; `:file` for a body sent from a file; `:done` for
the result to report), and only the handler writes to the socket. The head
has `read-timeout` to arrive; after that, each read of a body and each
write of a response has `idle-timeout`, so a long transfer is not cut off
while it keeps moving. Tests set `:read-timeout`, `:idle-timeout`,
`:max-connections` and `:limit` in the settings.

Connection fibers do not see the dynamic bindings of the code that started
the server, so `server/handler` captures `*err*` when it is made; the tests
rely on this to read the server's output.

## Command Line

`tosser send FILE` and `tosser receive [DIR]` are Gum subcommands, with
`:short` aliases `s` and `r` (a parse with an alias still gives the full
name in `:cmd`). Both take
`--host` and `--port`; `receive` also takes `--limit` (bytes, or with a K, M
or G suffix; 2G by default). Gum puts the help text and errors of a
subcommand on the root of its result as well, so `cli/run` reads them from
there.

`cli/serve` finds the advertised host, computes the digest of the file to
send, starts the server and then calls `sandbox` with `cli/forbidden`.
Code that runs after it cannot connect out (so the LAN address must be
found first), read the environment, compile, spawn or unmarshal. It keeps
file reads and writes and accepting connections. Check a change that
touches the request path with the built executable
(`test/executable.wattle`), not only in-process, since only the executable
calls `sandbox`.

The terminal shows the SHA-256 of the file being sent and of each file
received (computed as it is written), for checking with an independent tool
on the phone. The digests are not shown on the web pages: those arrive over
plain HTTP and could be forged along with the file.

## Security

Tosser does not use TLS, and Wattle has none. Anyone who can watch the
network can read the token and the files, and anyone who can tamper with
it can change them. The URL fragment cannot carry a key or a digest that
helps against tampering, since the code that would check it arrives over
the same connection. Say so plainly in the documentation rather than
adding schemes that only appear to help.


Tosser writes files that a stranger on the network might send it, so
changes to request handling and saving files need tests for the refusals as
well as for the successful path. In particular:

- Nothing is read or written without the token.
- A file name from an upload is reduced to its base name (`files/safe-name`).
  A name that is then empty, `.` or `..`, longer than 255 bytes, or holds a
  control character is skipped, and the skipped names are reported. Files
  are only created inside `DIR`.
- A name that already exists gets a suffix before its extension:
  `photo.jpg`, then `photo (1).jpg`, `photo (2).jpg`. Create files with an
  exclusive open, so an existing file is never overwritten.
- No upload is run, parsed as code or opened after it is saved.
- Configuration and upload data are never passed to `parse`, `eval` or
  `dofile`.

## Writing Wattle

Wattle is not Janet. Code copied from Janet or written from memory of it often
fails to parse or means something else:

- **Prefer persistent collections.** `[...]` is a persistent vector, `{...}`
  a persistent map and `#{...}` a set. `assoc`, `conj`, `dissoc` and `disj`
  return a new collection that shares structure with the old one, so build
  values with them rather than filling a table and converting it. A map
  cannot hold `nil` and `assoc` with a `nil` value removes the key. Do not
  `freeze` results. State that changes over the life of the server is a
  `var` holding a persistent map, replaced with `assoc`, not a mutable
  table.
- **Mutable literals use `!`**: `![]` is an array, `!{}` a table and `!""` a
  buffer. `@[]` and `@{}` are parse errors. Keep them for accumulating inside
  one function, such as building a response in a buffer or filling a QR
  matrix.
- **Functions that mutate end in `!`**: `buffer/clear!`, `buffer/push!`,
  `array/push!`, `put!`. Janet's names without `!` (`buffer/clear`) do not
  exist.
- **`merge` returns a mutable table.** Extend a map with
  `(assoc m :k v :k2 v2)`.
- **There is no persistent `update`**; write `(assoc m k (f (get m k)))`.
  `update!` and `update-in!` are for tables. `mapv`, `filterv`, `into`,
  `select-keys`, `assoc-in`, `eachp`, `doseq` and `some` do not exist. Use
  `find` with a predicate, or `any?` on values, in place of `some`.
- **Iterating a map**: `(each [k v] (pairs m) ...)`, or `eachk` and `eachv`.
- **`map`, `filter` and similar return arrays**, which compare by identity.
  Compare results with `==` in tests, or convert them.
- **`(...)` is a tuple** and is only for calls; use vectors for data. There
  are no structs.
- **Splice is `|`**: `(f |args)`, `["cmd" |args]`. A `;` starts a comment;
  `#` does not.
- **Short functions are `#(...)`**: `$` (or `$0`) is the first argument, `$1`
  the second and `$&` the rest. `|(...)` is a splice, not a function. If
  the body of a short function is a collection literal, it needs `do`, as
  in `#(do {:path $})`.
- **Quasiquote is a backtick and unquote is `~`**, as in a PEG grammar that
  calls a function: `` `(! ($ :d) ~f) ``. A grammar with nothing to
  unquote takes a plain quote, `'(seq :d+ -1)`; `~(...)` is an error. A
  backtick is not a string delimiter. Use `"..."` or a raw string,
  `"""..."""`, which drops the line break before its closing quotes.
  Docstrings use `"""`.
- **Parameter lists are vectors**, `& rest` binds a vector, and named options
  are `& {:keys [a b] :or {a 1}}`. Map patterns put the binding first:
  `{name :name}`.
- **Argument order differs from Janet in places**: `(string/join sep parts)`
  takes the separator first, like `string/split` and `string/find`.
- **`take` returns a lazy fiber.** Use `slice` for the first n elements of
  an indexed collection. The predicate over a collection is `every?`
  (there is no `all`), sorting is `sort`, and `array/remove!` removes from
  an array.
- **`for` has no step.** Use `(loop [i :range [start end step]] ...)`.
- **There are no UTF-8 helpers**; `length` counts bytes.
- **`print` does not show a collection's contents**; it prints
  `<vector 0x...>`. Use `pp` or `string/format` with `%p`.
- **`os/date` is UTC by default**, and `:month` and `:month-day` count from
  0.
- **`doc` is a macro**, so do not bind it as a name. `chr` is a compile-time
  macro that takes a literal.
- **Error helpers**: `error`, `errorf`, `assertf`, and `try` with a `([e] ...)`
  handler. `net/read` raises the string `"timeout"` when its timeout passes.

`man 7 wattle` describes the language and `../wattle/notes/LANGUAGE.md`
records how it differs from Janet. When unsure of a binding, check it with
`(doc sym)`. Run `wattle check <file>` on each changed file (one file per
call).

## Build

The build is declared in `info.edn` and driven by `wattle build exe`. There is
no `build.zig`.

```bash
wattle build exe                                        # zig-out/bin/tosser
wattle build exe --release fast -t x86_64-linux-musl    # static Linux binary
```

A musl build replaces `zig-out/bin/tosser`, so run `wattle build exe` again
before `wattle test`.

The man page source is `man/man1/tosser.1.predoc`. Regenerate
`man/man1/tosser.1` with `predoc man/man1/tosser.1.predoc -o
man/man1/tosser.1` and commit both. Code blocks in Predoc use four
backticks.

The man page covers both subcommands. Keep its OPTIONS, RESPONSES and
EXIT STATUS in step with `lib/cli.wattle` and `lib/server.wattle`.

The version stays `DEVEL` in `info.edn` and the man page between releases;
`RELEASING.md` describes a release.

## Testing

Tests are plain Wattle scripts in `test/`, using `deps/gum/test.wattle`
(`deftest`, `is`, `run-tests!`). Run them from the project root.

`wattle test` runs every file in `test/`, so `test/` holds only test files.
Fixtures and helper scripts go in `res/`.

Fixtures are committed trees in `res/fixtures/`. An empty directory holds a
`.gitkeep`, which `h/copy` leaves out. A test copies its fixture to
`tmp/test/` with `h/copy` (from `res/helpers/util.wattle`), works on the
copy, and removes it when it finishes, so the tests never change `res/`.
`tmp/` is ignored by Git.

```bash
wattle build exe      # test/executable.wattle runs zig-out/bin/tosser
wattle test
```

## Common Tasks

### Adding a CLI option
1. Add it to the rules in `lib/cli.wattle`, to `defaults` and to `settings`.
2. Update `man/man1/tosser.1.predoc`, regenerate `tosser.1`, and update the
   help text in `README.md` and `test/executable.wattle`.
3. Add an entry to the Unreleased section of `CHANGELOG.md`.

### Changing a response or a limit
1. Update `lib/server.wattle` and its tests.
2. Update RESPONSES in `man/man1/tosser.1.predoc` and regenerate `tosser.1`.
3. Add an entry to the Unreleased section of `CHANGELOG.md`.
