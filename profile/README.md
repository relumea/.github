<a href="https://relumea.ai/"><img src="relumea.png" width="1200" alt="Recovered source, proven byte for byte. Below it, a panel of lamps, one for each function of a sample binary; most are lit."></a>

relumea recovers C from stripped binaries, recompiles each function with the original toolchain and compares the result with the original bytes. A function counts as recovered only when that comparison says so.

[relumea.ai](https://relumea.ai/) · [Open the workbench](https://app.relumea.ai/)

## Open tools

| Repository | What it does |
| --- | --- |
| [rebrew](https://github.com/maci0/rebrew) | Compiles C with the target's own compiler and compares each function with the original binary. |
| [recoverage](https://github.com/maci0/recoverage) | Shows on a map which parts of a decompilation still compile to the original bytes. |
| [resembl](https://github.com/maci0/resembl) | Finds assembly that looks like a given snippet, even from a small fragment of a function. |
| [recompile-toolchains](https://github.com/maci0/recompile-toolchains) | Docker build files for legacy and modern C compilers, from 16-bit Microsoft C to console SDKs. It contains no compiler binaries. |
| [guild-rebrew](https://github.com/maci0/guild-rebrew) | A C89 reconstruction of the game Europa 1400: The Guild, built and checked with rebrew. |
