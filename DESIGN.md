# suqap design notes

Scope: attr verify for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Shallow clones hide history that age checks depend on, so the parser treats that case explicitly.
