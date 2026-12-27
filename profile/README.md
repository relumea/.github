<p>
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/relumea/.github/main/profile/banner-narrow-dark.png">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/relumea/.github/main/profile/banner-narrow-light.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/relumea/.github/main/profile/banner-dark.png">
    <img src="https://raw.githubusercontent.com/relumea/.github/main/profile/banner-light.png" width="1280" alt="Rebuild source code from a binary and check it byte for byte. FlashForge Adventurer 5M touchscreen application: 18,706 of 18,989 functions matched, 1 cell per function. Independent project, not affiliated with FlashForge.">
  </picture>
</p>

relumea recompiles recovered C with the original compiler and compares each function with the binary. The comparison tool is open source: [rebrew](https://github.com/maci0/rebrew).

[relumea.ai](https://relumea.ai/) · [Open the workbench](https://app.relumea.ai/) · [Support](https://relumea.ai/support)

Anyone can create an account. Uploads, analyses and the compile API open after approval.

## Open source

- [ad5m-decomp](https://github.com/maci0/ad5m-decomp) is the stock firmware of the FlashForge Adventurer 5M, a 3D printer, rebuilt with relumea. In its touchscreen application 98.51% of the functions match, 81.21% of the code by size. 14,576 of the 18,706 matches are `RELOC`, which does not compare addresses. Seven firmware images match byte for byte. No rebuilt image has been booted on a printer.
- [rebrew](https://github.com/maci0/rebrew) compiles C with the target's own compiler and compares each function with the original binary.
- [recoverage](https://github.com/maci0/recoverage) maps the recorded status of every range of a binary that is being decompiled.
- [resembl](https://github.com/maci0/resembl) finds assembly that looks like a given snippet, even from a small fragment of a function.
- [recompile-toolchains](https://github.com/maci0/recompile-toolchains) holds Docker build files for legacy and modern C compilers, from 16-bit Microsoft C to console SDKs. It contains no compiler binaries.
- [guild-rebrew](https://github.com/maci0/guild-rebrew) is a C89 reconstruction of the game Europa 1400: The Guild.
