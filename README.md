# base-app-haicc

The haicc command as an app: run with Bare, it boots the local root and sends commands to the mrepos.

One program for the whole command line, on every platform Bare runs on.
A platform's first step puts Bare in place and a `haicc` that starts this
app from its bundle; on Linux that is `haiccing/base-linux-haicc`.

```sh
bare base-app-haicc.bundle /run <argument>...
```

## Links

- [howto](howto/)
- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## Commands

- **A URI first** is a command for the mrepos:
  `haicc <URI> <protocol>/<action> <argument>...`. A URI is relative,
  without a leading slash: `.` is the local root, `host` the position
  `host` in it; `./sources` is a position named like one of haicc's own
  words. Go to this node
  position and execute the command that follows. It is asked as a
  request, its line as typed, dropped into the boot mrepo's inbox
  folder (`haicc/inbox`); what is returned is printed: what it says, then what is
  attached, a line each, content of one of AVRO's own types shown
  below its line; failed: on stderr, exit 1. `--request` before
  the URI prints the whole request, its record unpacked across lines;
  `--raw` the record as stored.
- **A `<protocol>/<action>` without a URI** is the machine level, above
  the root mrepo: `haicc boot/deploy` puts the boot mrepo in place and
  starts its runtime; `haicc boot/teardown` stops every runtime and
  removes what the deploy put in place, the packages' scripts with it
  (the user's kept); nothing there, a repeat: a warning, exit 0.
- **`haicc scripts`** lists the install's scripts, `<work>/scripts`:
  a package's as `<org>/<package>/<name>`, placed there by the deploy of
  an mrepo it is in; the user's by name. `haicc
  <URI> haicc/file <URI> <name>` reads one here and sends its lines as
  `haicc/script`, to run where its URI points.
- **`haicc sources`** lists the sources registered: the install's
  folders (`sources.list`), then where each download came from
  (`external.list`, a record); `unlink` takes one off its list.
- **`haicc --help`** prints the forms, with examples.

## Record

What a command becomes, in the boot mrepo's inbox folder
(`<work>/mrepos/boot/haicc/inbox/`), a record around a request, its
topic the plane's inbox:

```
{
  "topic": "/haicc/inbox",
  "key": null,
  "offset": 1795400000001,
  "timestamp": "2026-11-14T02:02:29.120Z",
  "headers": { "valueType": "haiccing/base-package-runtime/request" },
  "value": {
    "command": "haicc host service/start",
    "from": "terminal",
    "to": "local/boot",
    "reply": "/haicc/terminal",
    "number": null,
    "parent": null,
    "sent": null,
    "form": null,
    "processing": { "log": [], "metrics": null, "changed": [], "waiting": null, "continuation": null },
    "returned": null
  }
}
```

At the root the command goes plain, `haicc . boot/deploy host x` as
`boot/deploy host x`; anywhere else the `haicc` command goes as it is.
The parts go as typed, unnamed; the mrepo interprets them.

## Exit codes

- `0`: done.
- `1`: the command's own error, from the mrepo, also said on stderr.
- `2`: not a command line `haicc` reads (a word that is none of its
  own commands, a URI with no command after it), or its arguments
  wrong. A protocol or an action the mrepo has not is the mrepo's
  answer, an error: `1`.
- `3`: something is missing: the boot mrepo, a package, a download.
- `4`: no response in time.
- `5`: a response whose request is not returned.

## Environment

`HAICC_HOME` and `HAICC_WORK` name haicc's own folder and the work
folder; `HAICC_TIMEOUT`, `HAICC_RAW` and `HAICC_REQUEST` set the wait
and the printing. The module's `main` documents each. The width a
record is printed to is set with `haicc output`.

## Package

- `run.js`: the program. It hands the command line, the environment and
  the Bare running it to `main` of `haicc-base-app`, and exits with what
  it returns.
- `main.js`: the dispatcher, the bundle's main, generated. The program is
  its `/run` entry, named first so that a URI is never taken for a test.
- No mrepo side: an app is not linked into an mrepo.
