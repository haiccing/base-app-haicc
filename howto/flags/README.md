# flags

Flags given to a command: how much its log holds, the layer it reads, a script to go on with.

Flags belong to a step of the command: after the last command's URI,
the last command's, to the end of the line; after a URI followed by
`--`, that step's, holding down the chain until changed.

## Steps

The script, [steps.haicc](steps.haicc): each line as typed after `haicc`, what it answers under it; run with `howto/run`, shown here at info extraction.

## Notes

- **`log`**: `info` (without it), `verbose`, `debug`. **`layer`**:
  `main` without it. **`help`**: the last command explained where it
  would run, not run: where it stands and what is offered there too
  (`help/annotate`, `haiccing/base-package-help`).
  **`feedback`**: every word after it its text, the last command not
  run, the text recorded where it would run, read back with
  `haici/read` (`haiccing/base-package-haici`). `container` comes back
  with the container package, when it is brought over.
