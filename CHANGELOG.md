# Changelog

Each release lists what changed since the release before it. The changes made
since the most recent release are under Unreleased.

## Unreleased

## 0.1.0 (2026-11-28)

The first release of Tosser, a utility that moves files between a computer
and a phone on the same network. Tosser prints a QR code that opens a page in
the phone's browser, and exits once a transfer completes. Specifically:

- `tosser send FILE` (or `tosser s`) serves the file as a download.
- `tosser receive [DIR]` (or `tosser r`) serves a page that uploads one or
  more files into `DIR`. A name that exists gets a number before its
  extension, so no file is overwritten, and names that cannot be used
  safely are skipped. Uploads are limited to 2 GiB by default (`--limit`).
- The URL holds a random token, and every other path gets the same 404.
  Only one transfer runs at a time.
- The terminal shows the SHA-256 digest of the file sent and of each file
  received.
- Tosser finds this computer's address on the local network, or uses the
  one given with `--host`. It listens on a free port unless given `--port`.
- Once listening, Tosser gives up the capabilities it does not need, such as
  compiling code, reading the environment and making outbound connections.
- Tosser does not use TLS; see SECURITY in `tosser(1)`.
