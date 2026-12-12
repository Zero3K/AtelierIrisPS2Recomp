# Atelier Iris: Eternal Mana Recompilation

A work-in-progress static recompilation project for the USA PlayStation 2 release
of *Atelier Iris: Eternal Mana* (SLUS-21113), targeting Windows and Linux.

The project uses [PS2Recomp](https://github.com/ran-j/PS2Recomp). PS2Recomp is
experimental; this repository does not yet include game-specific analysis,
generated code, or runtime changes, so it does not currently produce a playable
game.

## Requirements

- A legally obtained USA game disc. Disc images, ELF files, and game assets are
  not included in or distributed by this repository.
- [PS2Recomp](https://github.com/ran-j/PS2Recomp), including its submodules.
- CMake 3.21 or newer and a C++20 compiler.
- Ghidra for function discovery in the retail ELF.
- A host CPU with SSE4.1 support for the x86-64 runtime.

## Recompilation workflow

1. Make a personal disc image from your legally owned disc using tools
   appropriate for your system, then extract the game's `SLUS_211.13` ELF.
   Keep the image, ELF, and extracted assets outside this repository.
2. Clone and build PS2Recomp following its
   [build instructions](https://github.com/ran-j/PS2Recomp#build). On Windows
   and Linux, its runtime also needs the host dependencies listed in the
   upstream build instructions.
3. Open the extracted ELF in Ghidra and run
   `ps2xRecomp/tools/ghidra/ExportPS2Functions.java` from PS2Recomp. Retain the
   generated function map and TOML configuration locally.
4. Configure the TOML to point to your extracted ELF, Ghidra function map, and
   a local output directory. Run PS2Recomp with that configuration to generate
   C++.
5. Build the generated C++ together with the PS2Recomp runtime for Windows or
   Linux. Resolve game-specific runtime gaps and validate from a cold boot;
   static translation alone does not ensure the game runs correctly.

The ELF, map, configuration, generated C++, and any other data derived from the
game are local inputs and must not be committed here. Do not share or download
game files from this project.

## Current status

This repository currently contains only project metadata and these setup
instructions. A playable build still requires a Ghidra-exported function map,
PS2Recomp configuration and generated output, as well as implementation and
testing of any game-specific runtime support the title needs.
