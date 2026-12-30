# bobtoolkit

**BDK category library — general utilities.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

General-purpose utility libraries: formatting, logging, and core C++ utility collections.

## Reference submodules (5)

| Path | Source | Pin |
|---|---|---|
| libs/abseil | https://github.com/abseil/abseil-cpp.git | 0421b82fcd8b16d3a581785f9e140188ab8a3197 |
| libs/boost | https://github.com/boostorg/boost.git | 76342cfd02a2f4004acc4f7b13a8c4d7ca8b2cbe |
| libs/fmt | https://github.com/fmtlib/fmt.git | 2fc1b791713ef2f933afae35870577581f3e008d |
| libs/folly | https://github.com/facebook/folly.git | a3d9f7781a9ba6ca7fc76afb098d49abd4428390 |
| libs/spdlog | https://github.com/gabime/spdlog.git | c8143c8df9ba3c3034be0e8f7b0a48409d1914d1 |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
