# factory-rehearsal

A scratch repository for rehearsing the software factory's workflow-merge steps
(ToposBio/software-factory#1072 onward). Nothing here is real work.

- `pr` (`.github/workflows/ci.yml`) is the required check. A pull request that adds a file
  named `FAIL` turns it red.
- `demos` (`.github/workflows/demos.yml`) is advisory. A pull request that adds `DEMOS_FAIL`
  turns it red.
- `factory.toml` lists the paths only a person merges.
