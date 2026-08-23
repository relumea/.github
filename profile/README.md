# Relumea

AI-powered reverse engineering and codebase intelligence. We build tools that turn compiled binaries back into readable, verified C source code.

## What we do

Relumea combines compiler-in-the-loop verification, knowledge graphs, and multi-agent AI workflows to make decompilation accurate, measurable, and collaborative.

## Projects

| Project | What it does |
|---------|-------------|
| [rebrew](https://github.com/maci0/rebrew) | Compiler-in-the-loop decompilation workbench. Genetic algorithm matching, symbolic equivalence proofs, source scaffolding. |
| [rebrew-toolchains](https://github.com/maci0/rebrew-toolchains) | Docker images for legacy compilers (MSVC 1.0-11.0, Borland, Watcom, Delphi). Pinned, reproducible, ready to mount. |
| [recompile](https://github.com/relumea/recompile) | Compiler-as-a-service API over the toolchain zoo. Submit source, get back compiled artifacts. |
| [recoverage](https://github.com/maci0/recoverage) | Byte-level coverage dashboard for decompilation projects. Defrag map for your decomp. |
| [resembl](https://github.com/maci0/resembl) | Assembly code similarity search using MinHash + LSH. Find known functions in unknown binaries. |
| [guild-rebrew](https://github.com/maci0/guild-rebrew) | Byte-identical C89 reconstruction of Europa 1400: The Guild (`server.dll`). |
