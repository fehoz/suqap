# Using suqap

Need attr verify for Git repositories without pulling in a framework? suqap does that one job in plain Python.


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
