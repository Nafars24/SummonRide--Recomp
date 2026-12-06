<!--
  Placeholders to replace before publishing:
    <your-username>, <your-repo>, the logo path, the Discord link, the LICENSE choice.
  Delete this comment when done.
-->

<p align="center">
  <!-- <img src="docs/logo.png" alt="Summonride Recompiled" width="520"> -->
  <b><font size="6">Kamen Rider: Summonride! Recompiled</font></b>
</p>

<p align="center">
  An experimental native PC port of the PlayStation 3 game <i>Kamen Rider: Summonride!</i>,
  made by statically recompiling its PowerPC binary with
  <a href="https://github.com/sp00nznet/ps3recomp">ps3recomp</a>.
</p>

<p align="center">
  <a href="https://github.com/<your-username>/<your-repo>/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/<your-username>/<your-repo>?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/<your-username>/<your-repo>/issues"><img alt="Issues" src="https://img.shields.io/github/issues/<your-username>/<your-repo>?style=for-the-badge&logo=github"></a>
  <img alt="Status" src="https://img.shields.io/badge/status-early_experiment-orange?style=for-the-badge">
</p>

> [!WARNING]
> **This is not playable yet.** At the moment the game boots, runs its own code,
> installs its data and opens a Direct3D 12 window, but the window stays **black**.
> There is no download, no installer, and no release. This repository is a work in
> progress and a record of how far it has got. See [Status](#status).

---

## Why this exists

I wanted to know whether a PS3 game could be turned into a normal Windows
program without an emulator in the middle, and whether I could do it as
someone who had never touched a disassembler before.

I do not think this replaces emulation. [RPCS3](https://github.com/RPCS3/rpcs3)
already plays a large part of the PS3 library, and if you only want to play this
game, use it. This project is about the other question: what does it take to
get one specific game running natively?

If it makes one other person curious enough to open a disassembler, it has
already been worth it.

## What "recompiled" means here

A normal emulator reads PS3 machine code while the game runs. A static
recompilation reads it once, ahead of time, and writes it back out as C++ that
a normal compiler can build. The result is a regular Windows executable.

What that does and does not do:

| Part of the PS3 | How it is handled here |
|---|---|
| PPU (the main CPU) | Lifted to C++ ahead of time. 17,594 functions went in; the lifter produced 57,466 after splitting and adding entry wrappers. |
| SPU (the helper cores) | Two SPU programs are embedded in the executable. Both are lifted to C. |
| PS3 operating system | Replaced by HLE (high level emulation) modules from ps3recomp. |
| RSX (the GPU) | The command stream is read at run time and drawn through Direct3D 12. This part is **not** recompiled, it is the same kind of work an emulator does. |

So the CPU side is a port, and the graphics side still behaves like an
emulator. Saying that plainly is more useful than overselling it.

Everything is built on **ps3recomp** (version 0.20.0 when I wrote this). It
provides the lifter, the runtime and the HLE modules. The game-specific project
here sits on top of its `templates/project`.

## Status

This is a snapshot from the last test I ran. Treat anything marked "not tested"
as unknown, not as working.

| Stage | State |
|---|---|
| Decrypt `EBOOT.BIN` to a plain ELF (via RPCS3) | Done |
| Find functions and imports | Done. 301 firmware imports across 21 libraries. |
| Lift the PPU code to C++ | Done. 117 source files, about 6 GB of generated code. |
| Build and link a Windows executable | Done (clang-cl, Release). |
| Lift the SPU programs | Done, with one local patch. See [SPU code boundary](#spu-code-boundary-local-patch). |
| Boot, run the C++ constructors, create threads | Works |
| Read the game's files and install its extra data to the virtual HDD | Works (about 1.2 GB written) |
| Open a Direct3D 12 window and render something | The window opens, the game submits draws, **the picture is black** |
| Save data (`cellSaveData`) | In progress. One entry point (`cellSaveDataListAutoSave`) had no handler, and a fix is being tested. |
| `cellSearch*`, FreeType fonts | Not implemented in the toolkit. At least one of them may be what the game is waiting on. Not confirmed. |
| Video playback (`cellSail`, `.pam` movies) | Not tested |
| Audio output | Not tested |
| Controller input | Wired to XInput. Not tested. |

### What is known about the black screen

I do not know the cause yet, and I would rather say that than guess. What the
logs do show:

- The game is not frozen. It issues about 200 frame flips per second and the
  GPU command queue is being consumed.
- Each frame contains only a handful of full screen draws.
- A few firmware calls are answered with a fake "success" and no follow up
  callback, so the game may be waiting for a reply that never comes.

That is a lead, not a conclusion.

## How AI was used

> [!NOTE]
> Edit this section to describe your own workflow. This is a draft.

I used AI assistants as a development tool. [Claude](https://claude.ai) read
the ps3recomp source and logs with me, helped write small patches, and
suggested what to measure next. Earlier attempts with other chatbots went
nowhere, mostly because recompilation cannot be done in one prompt: it is a long
loop of build, run, read the log, change one thing.

The goal, the testing and the decision about what to try next were mine. Every
conclusion in [Status](#status) comes from a log I actually ran, not from a
model's guess.

## Building it yourself

No game data is included here, and none ever will be. You need **your own copy
of the disc** and the PS3 firmware installed in RPCS3.

> [!IMPORTANT]
> This only works for the original Japanese release, title ID `BLJS10288`. A
> different region or a patched executable will have different addresses.

### What you need

- Windows 10 or 11, 64 bit
- Visual Studio with the C++ workload **and** the "C++ Clang tools for Windows"
  component (the project is built with `clang-cl`, plain `cl` does not work)
- CMake 3.20 or newer, Ninja, Python 3.10 or newer
- `pip install -r requirements.txt` from the ps3recomp folder
- RPCS3 with the PS3 firmware installed (used once to decrypt the executable, and
  at run time for the system fonts)
- About 12 GB of RAM and **at least 40 GB of free disk**. The generated C++ alone
  is around 6 GB, and the build output is much larger.

### Layout

```
D:\recomp\
├── ps3recomp\                  <- https://github.com/sp00nznet/ps3recomp
└── summonride\                 <- this repository
    ├── input\
    │   ├── EBOOT.elf           <- decrypted with RPCS3 (not in the repo)
    │   └── PS3_GAME\           <- junction to your disc dump (not in the repo)
    ├── game\BLJS10288\         <- your disc dump (not in the repo)
    ├── analysis\               <- generated
    ├── recomp\                 <- generated, about 6 GB
    └── build\                  <- generated
```

Keep the path short and free of spaces.

### Steps

Run these from an **x64 Native Tools Command Prompt** unless a step says
otherwise.

**1. Analyse the executable and lift the PPU code**

```bat
python ..\ps3recomp\tools\ppu_loader.py input\EBOOT.elf -o analysis\

python ..\ps3recomp\tools\ppu_lifter.py input\EBOOT.elf ^
    --functions analysis\EBOOT.functions.json ^
    --hle-stubs analysis\EBOOT.imports.json ^
    --output recomp\
```

The `--hle-stubs` option is required. Without it, the first firmware call lands on
a raw instruction word and the game crashes.

**2. Point the project at your game files**

```powershell
New-Item -ItemType Junction -Path input\PS3_GAME -Target game\BLJS10288\PS3_GAME
```

Do not delete this junction with `Remove-Item -Recurse` on Windows PowerShell 5.1,
it can delete the real files. Use `cmd /c rmdir input\PS3_GAME`.

**3. Configure and build**

Release with `/O1` keeps compile time and memory reasonable for files this big.
The default Debug build is far slower.

```bat
cmake -S . -B build -G Ninja ^
  -DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl ^
  -DCMAKE_BUILD_TYPE=Release ^
  "-DCMAKE_C_FLAGS_RELEASE=/O1 /DNDEBUG" "-DCMAKE_CXX_FLAGS_RELEASE=/O1 /DNDEBUG" ^
  -DPS3RECOMP_DIR=D:/recomp/ps3recomp ^
  -DRECOMP_DIR=D:/recomp/summonride/recomp ^
  -DPORT_ENABLE_SPU=OFF

cmake --build build -j 2 > build.log 2>&1
```

The first full build takes **hours**. `-j 2` is deliberate: each generated file is
about 600,000 lines and uses several GB of RAM to compile. Raise it only if you
have the memory.

### SPU code boundary (local patch)

The game's larger SPU program (95,636 bytes) has a block of text strings stored
inside its code segment. The lifter tries to read those strings as instructions,
reports them as unsupported, and refuses the whole program, so the game then
waits forever for an SPU job that was never registered.

ps3recomp's own `lift` step takes a `--code-end` option for exactly this, but the
automatic SPU pipeline does not pass it through. `tools/patch_spu_codeend.py` in
this repository adds a small environment variable to the pipeline so you can
supply the boundary for this one program. It changes the ps3recomp checkout on
your machine only. It is not an upstream change.

```bat
python tools\patch_spu_codeend.py

set PS3RECOMP_SPU_CODE_END=e33837bb=0x17198
cmake -S . -B build -DPORT_ENABLE_SPU=ON -DPORT_SPU_INPUTS=D:/recomp/summonride/input/EBOOT.elf
cmake --build build -j 2
```

The variable must be set in the same window for both the configure and the build
step. The boundary `0x17198` was read from the disassembly of this specific
program. Do not reuse it for another game.

### Running

```bat
set "PS3_DEV_FLASH=C:\path\to\rpcs3\dev_flash"
build\MyGameRecomp.exe input\EBOOT.elf run\vfs
```

The game writes about 1.2 GB of installed data under `input\game\` on the first
run. Close it with the window's close button. Output goes to the console, so
redirect it to a file (`> run.log 2>&1`) if you want to read it.

## Reporting a bug

Open an [issue](https://github.com/<your-username>/<your-repo>/issues/new). Useful
reports include your `run.log`, your GPU, and what you changed. If you can read
PowerPC or the ps3recomp source, pointers are very welcome, especially on the
black screen.

## What is in this repository

Only my own source: the project `CMakeLists.txt`, `main.cpp`, `stubs.cpp`, the
helper scripts in `tools/`, and this README.

It deliberately does **not** contain the game, the decrypted executable, the
generated `recomp\` or `analysis\` folders, the build output, or any disc data.
ps3recomp ships a checker for this, run it before every push:

```bat
python ..\ps3recomp\tools\check_public_tree.py --root .
```

## Thanks

- **[ps3recomp](https://github.com/sp00nznet/ps3recomp)** and its contributors.
  This project is a game specific layer over their toolkit, and several of the
  other ports built on it (flOw, Killzone 2, Scott Pilgrim, Marvel: Ultimate
  Alliance) were my reference for what a first boot looks like.
- **[RPCS3](https://github.com/RPCS3/rpcs3)**, for the decryption path and the
  firmware files, and for years of documentation on how the PS3 works.
- Everyone who writes down what they learned about the PS3.

## Licence and the legal bit

The code written for this repository is released under the licence in
[LICENSE](LICENSE) (choose one before publishing; MIT is a common choice).
It does not cover *Kamen Rider: Summonride!* or any of its data. Bring your own
game.

Not affiliated with or endorsed by Bandai Namco, Toei Company, Ishimori
Productions, or Sony. All trademarks belong to their owners.

Nothing here is sold, and nobody should ask you for money for it.

Built by [<your-username>](https://github.com/<your-username>).
