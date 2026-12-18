# bobtoolkit

**bobtoolkit — the general utilities category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/fmt | fmtlib/fmt | 2fc1b791713ef2f933afae35870577581f3e008d |
| libs/spdlog | gabime/spdlog | c8143c8df9ba3c3034be0e8f7b0a48409d1914d1 |
| libs/abseil | abseil/abseil-cpp | 0421b82fcd8b16d3a581785f9e140188ab8a3197 |
| libs/folly | facebook/folly | a3d9f7781a9ba6ca7fc76afb098d49abd4428390 |
| libs/boost | boostorg/boost | 76342cfd02a2f4004acc4f7b13a8c4d7ca8b2cbe |
