<a href="https://relumea.ai/"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="banner-narrow-dark.png">
  <source media="(max-width: 600px)" srcset="banner-narrow-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.png">
  <img src="banner-light.png" width="1280" alt="Recovered source, proven byte for byte. Below it, a panel of lamps, one for each of the 412 functions of a sample binary; 351 are lit.">
</picture></a>

relumea recovers C from stripped binaries, recompiles each function with the original toolchain and compares the result with the original bytes. A function counts as recovered only when that comparison says so.

[relumea.ai](https://relumea.ai/) · [Open the workbench](https://app.relumea.ai/)

## Open tools

- [rebrew](https://github.com/maci0/rebrew) compiles C with the target's own compiler and compares each function with the original binary.
- [recoverage](https://github.com/maci0/recoverage) shows on a map which parts of a decompilation still compile to the original bytes.
- [resembl](https://github.com/maci0/resembl) finds assembly that looks like a given snippet, even from a small fragment of a function.
- [recompile-toolchains](https://github.com/maci0/recompile-toolchains) holds Docker build files for legacy and modern C compilers, from 16-bit Microsoft C to console SDKs. It contains no compiler binaries.
- [guild-rebrew](https://github.com/maci0/guild-rebrew) is a C89 reconstruction of the game Europa 1400: The Guild, built and checked with rebrew.
