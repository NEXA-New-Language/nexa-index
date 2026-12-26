# NEXA package index

The curated index behind `ilico add <name>` and `ilico search`. There is no
hosted registry and no account system: this repository is the registry,
and publishing is a pull request.

```sh
ilico search math     # find packages
ilico add math        # add the latest indexed version to ilico.toml
ilico add math@0.2.0  # or pin an exact version
```

Since NEXA v2.0.0 the command is `ilico` and project files are
`ilico.toml` / `ilico.lock` (renamed from `nexa.toml` / `nexa.lock`;
the old names are not read). The language is still NEXA.

## How it works

Each package has one file, `packages/<name>.toml`:

```toml
name = "math"
description = "Small math helpers for NEXA"
git = "https://github.com/NEXA-New-Language/nexa-packages"
subdir = "packages/math"

[[versions]]
version = "0.1.0"
tag = "v0.1.0"
rev = "<full commit SHA the tag points at>"
```

`ilico add <name>` reads this index (through a local git cache), writes the
dependency into your `ilico.toml` as a git dependency pinned to the reviewed
commit (`rev`), and records `git+<url>#<SHA>` in `ilico.lock`. Cached commits
rebuild offline; only `ilico update` fetches. Version ranges are not
supported yet — versions are exact.

## Publishing a package

1. Put your library in a public git repository as a NEXA project:
   `ilico.toml` at the root (its `[project] name` is the package name),
   the entry file named by `[build] entry`, a README, and a license.
2. Tag the release (e.g. `v0.1.0`) and note the full commit SHA it
   points at (`git rev-parse v0.1.0^{commit}`).
3. Open a pull request here adding `packages/<name>.toml` (or appending a
   `[[versions]]` block for a new version of your package). One file per
   package keeps publish PRs conflict-free.

Review checks that the name is not confusingly similar to an existing
package, the repository is really the package it claims to be, and the
pinned commit matches the tag. That review is the trust model — there is
no automated malware scanning.

## Security premise

NEXA packages are source-only and nothing runs at build/fetch time (no
postinstall-style hooks). But dependency code runs at runtime with your
program's full permissions — file access via `save_text`/`load_text` is
not sandboxed. Only add packages you trust, and read the code: the
lockfile pins the exact commit, so what you reviewed is what builds.

## Official packages

- `math` — small math helpers ([packages/math](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/math))
- `strings` — string helpers ([packages/strings](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/strings))
- `arrays` — array utilities ([packages/arrays](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/arrays))
- `random` — deterministic seeded pseudo-random numbers ([packages/random](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/random))
- `easing` — animation easing functions ([packages/easing](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/easing))
- `vec` — 2D/3D vector math ([packages/vec](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/vec))
- `color` — RGB/HSL/HSV color conversion ([packages/color](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/color))
- `date` — proleptic Gregorian calendar math ([packages/date](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/date))
- `noise` — deterministic value noise and fbm ([packages/noise](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/noise))
- `collections` — stack, queue, and set ([packages/collections](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/collections))
- `format` — number, money, byte-size and duration formatting ([packages/format](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/format))
- `csv` — CSV parse and stringify with quoted fields ([packages/csv](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/csv))
- `config` — key=value config text with sections ([packages/config](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/config))
- `stats` — mean, median, variance, correlation, regression ([packages/stats](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/stats))
- `geometry` — 2D points, rectangles, circles, overlap tests ([packages/geometry](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/geometry))
- `pathfind` — grid shortest path (BFS) ([packages/pathfind](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/pathfind))
- `units` — temperature, length, weight, data, time conversions ([packages/units](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/units))
- `validate` — email, URL, number and form-input checks ([packages/validate](https://github.com/NEXA-New-Language/nexa-packages/tree/main/packages/validate))
