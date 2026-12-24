# NEXA package index

The curated index behind `nexa add <name>` and `nexa search`. There is no
hosted registry and no account system: this repository is the registry,
and publishing is a pull request.

```sh
nexa search math     # find packages
nexa add math        # add the latest indexed version to nexa.toml
nexa add math@0.1.0  # or pin an exact version
```

## How it works

Each package has one file, `packages/<name>.toml`:

```toml
name = "math"
description = "Small math helpers for NEXA"
git = "https://github.com/NEXA-New-Language/nexa-math"

[[versions]]
version = "0.1.0"
tag = "v0.1.0"
rev = "<full commit SHA the tag points at>"
```

`nexa add <name>` reads this index (through a local git cache), writes the
dependency into your `nexa.toml` as a git dependency pinned to the reviewed
commit (`rev`), and records `git+<url>#<SHA>` in `nexa.lock`. Cached commits
rebuild offline; only `nexa update` fetches. Version ranges are not
supported yet — versions are exact.

## Publishing a package

1. Put your library in a public git repository as a NEXA project:
   `nexa.toml` at the root (its `[project] name` is the package name),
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

- `math` — small math helpers ([nexa-math](https://github.com/NEXA-New-Language/nexa-math))
- `strings` — string helpers ([nexa-strings](https://github.com/NEXA-New-Language/nexa-strings))
- `arrays` — array utilities ([nexa-arrays](https://github.com/NEXA-New-Language/nexa-arrays))
- `random` — deterministic seeded pseudo-random numbers ([nexa-random](https://github.com/NEXA-New-Language/nexa-random))
- `easing` — animation easing functions ([nexa-easing](https://github.com/NEXA-New-Language/nexa-easing))
- `vec` — 2D/3D vector math ([nexa-vec](https://github.com/NEXA-New-Language/nexa-vec))
- `color` — RGB/HSL/HSV color conversion ([nexa-color](https://github.com/NEXA-New-Language/nexa-color))
- `date` — proleptic Gregorian calendar math ([nexa-date](https://github.com/NEXA-New-Language/nexa-date))
- `noise` — deterministic value noise and fbm ([nexa-noise](https://github.com/NEXA-New-Language/nexa-noise))
- `collections` — stack, queue, and set ([nexa-collections](https://github.com/NEXA-New-Language/nexa-collections))
- `format` — number, money, byte-size and duration formatting ([nexa-format](https://github.com/NEXA-New-Language/nexa-format))
- `csv` — CSV parse and stringify with quoted fields ([nexa-csv](https://github.com/NEXA-New-Language/nexa-csv))
- `config` — key=value config text with sections ([nexa-config](https://github.com/NEXA-New-Language/nexa-config))
- `stats` — mean, median, variance, correlation, regression ([nexa-stats](https://github.com/NEXA-New-Language/nexa-stats))
- `geometry` — 2D points, rectangles, circles, overlap tests ([nexa-geometry](https://github.com/NEXA-New-Language/nexa-geometry))
- `pathfind` — grid shortest path (BFS) ([nexa-pathfind](https://github.com/NEXA-New-Language/nexa-pathfind))
- `units` — temperature, length, weight, data, time conversions ([nexa-units](https://github.com/NEXA-New-Language/nexa-units))
- `validate` — email, URL, number and form-input checks ([nexa-validate](https://github.com/NEXA-New-Language/nexa-validate))
