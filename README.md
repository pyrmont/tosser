# Tosser

[![Latest Release][release-badge]][release-latest]
[![Test Status][test-badge]][test-status]

[release-badge]: https://img.shields.io/github/v/release/pyrmont/tosser
[release-latest]: https://github.com/pyrmont/tosser/releases/latest
[test-badge]: https://github.com/pyrmont/tosser/actions/workflows/test.yml/badge.svg
[test-status]: https://github.com/pyrmont/tosser/actions/workflows/test.yml

Tosser copies files between a computer and a phone on the same network. This
repository provides `tosser`, a command-line utility written in the
[Wattle][] programming language.

[Wattle]: https://github.com/pyrmont/wattle

![Tosser sending a file](res/images/send.png)

When it runs, Tosser starts a web server and prints a QR code in the terminal.
Scanning the code with the phone's camera launches the phone's browser and
either downloads or offers to upload. Tosser exits once the transfer completes.
Nothing needs to be installed on the phone.

## Building

To build the `tosser` binary from source, you need [Zig][] 0.17.1 and
Wattle, installed with the `<prefix>/share/wattle` support files. `-p` gives
the Wattle install prefix, or set `WATTLE_PREFIX` instead:

[Zig]: https://ziglang.org

```console
$ git clone https://github.com/pyrmont/tosser
$ cd tosser
$ wattle -p ~/.local build exe --release fast
```

The executable is at `zig-out/bin/tosser`. It includes the Wattle runtime, so
the target system does not need Wattle to be installed.

Tosser builds for Unix-like systems. Windows is not supported.

## Installing

Move the `tosser` binary somewhere on your path and the man page to the
appropriate location. For example:

```console
# use sudo or doas depending on the permissions of the target directories
$ sudo cp zig-out/bin/tosser /usr/local/bin/
$ sudo cp man/man1/tosser.1 /usr/local/share/man/man1/
```

If you have Wattle installed, you can instead build and install `tosser` and
its man page under your `WATTLE_PREFIX` in one step:

```console
$ wattle apps install https://github.com/pyrmont/tosser
```

## Using

Tosser has two subcommands, `send` and `receive`, which can be shortened to
`s` and `r`. The computer and the phone must be on the same network. See
[`tosser(1)`][tosser-man] for the full reference (`man tosser`).

[tosser-man]: man/man1/tosser.1.predoc

### Sending a File

```
Usage: tosser send [--host <address>] [--port <port>] <file>

Send a file to the phone.

Parameters:

 file    The file to send.

Options:

 -H, --host <address>    The address to listen on and to put in the URL. By default, Tosser listens on every interface
                         and uses this machine's address on the local network.
 -p, --port <port>       The port to listen on. By default, the system picks a free port.
 -h, --help              Show this help message.
```

Run `tosser send` with the file and scan the QR code:

```console
$ tosser s holiday.mov
```

The phone's browser downloads the file. On iOS, Safari asks before
downloading and saves the file in the Files app.

### Receiving Files

```
Usage: tosser receive [--host <address>] [--port <port>] [--limit <size>] [<dir>]

Receive files from the phone.

Parameters:

 dir    The directory to save files in. (Default: the current directory)

Options:

 -H, --host <address>    The address to listen on and to put in the URL. By default, Tosser listens on every interface
                         and uses this machine's address on the local network.
 -p, --port <port>       The port to listen on. By default, the system picks a free port.
 -l, --limit <size>      The largest upload accepted, in bytes or with a suffix of K, M or G (powers of 1024).
                         (Default: 2G)
 -h, --help              Show this help message.
```

Run `tosser receive` with the directory to save files in and scan the QR
code:

```console
$ tosser r ~/Downloads
```

The page on the phone has a file picker that accepts one or more files.
Tosser saves each file under its own name. If a file of that name exists,
Tosser adds a number before the extension, as in `photo (1).jpg`, and never
overwrites a file. Names that cannot be used safely, such as `..`, are
skipped and listed in the terminal.

### Choosing the Address

Tosser puts this computer's address on the local network in the URL. Tosser
will try to work out the computer's address but if it gets it wrong, you can
specify the address the phone should use by passing `--host`:

```console
$ tosser r --host 192.168.1.20
```

### Checking a File

The terminal shows the SHA-256 digest of the file that is sent and of each
file that is received. To confirm that a file arrived intact, compare the
digest with one computed on the phone.

## Security

Tosser transmits pages and files over plain HTTP. Anyone who can watch the
network can read them and anyone with the capacity to tamper can be in the
middle. Use Tosser on networks you trust, such as your home network.

## Testing

Build the executable, then run the tests from the project root:

```console
$ wattle build exe
$ wattle test
```

The [test workflow][test-status] builds and tests Tosser on Linux and macOS.
The argument parser and the test framework are vendored from Wattle's Gum
library in `deps/gum/`, with their licences.

## Bugs

Found a bug? I'd love to know about it. The best way is to report your bug in
the [Issues][] section on GitHub.

[Issues]: https://github.com/pyrmont/tosser/issues

## Licence

Tosser is licensed under the MIT Licence. See [LICENSE][] for more details.

[LICENSE]: LICENSE
