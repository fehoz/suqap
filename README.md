# suqap

Need attr verify for Git repositories without pulling in a framework? suqap does that one job in plain Python.

suqap: compact git utility for attr verify (python)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Install

```sh
pip install git+https://github.com/fehoz/suqap
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m suqap input.git
```

Or from code:

```python
from main import run

status = run(["--strict", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N refs |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: default branch names vary between main, master and others, and commit dates and author dates differ after a rebase.

## Edge cases it handles

- Tags can be lightweight or annotated, with different metadata.
- Branch names can contain slashes, which look like paths.
- Merged branches are not always deleted on the remote.
- Shallow clones hide history that age checks depend on.

## FAQ

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Default branch names vary between main, master and others. Commit dates and author dates differ after a rebase. Tags can be lightweight or annotated, with different metadata. Branch names can contain slashes, which look like paths. Merged branches are not always deleted on the remote. Shallow clones hide history that age checks depend on.

## Example report

```
suqap: ref 1: ok - default branch names vary between main, master and others
suqap: ref 2: ok - commit dates and author dates differ after a rebase
suqap: ref 3: ok - tags can be lightweight or annotated, with different metadat
suqap: ref 4: warn - branch names can contain slashes, which look like paths
suqap: ref 5: fix - merged branches are not always deleted on the remote
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- unreleased: initial version.
