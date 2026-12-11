# Lessons learned: decompiling Ultima I byte for byte

This repository rebuilds the five programs of the DOS Ultima I (GEN, ULTIMA, OUT, SPACE and
MONDAIN) identical to the GOG files, from C and MASM source built with Lattice C 3.10, MASM 3.00
and LINK in a headless DOSBox. Ultima 0's decompilation took several of its methods and tools
from this one. This file collects what the work taught:
the order of work that got there, what the compiler does that a source must reproduce, and what
is still open.

It is the "why". The how-to is elsewhere and is linked, not repeated:
- [MATCHING.md](MATCHING.md): the toolchain, the matching loop for one function, and the code
  shapes learned on GEN.EXE;
- [HANDOFF.md](HANDOFF.md): the toolchain facts, the build, the steps that got each EXE to an
  identical link, and the conventions;
- `src/*/INTEGRATION.md`: how each EXE's C was cut into modules;
- `src/*/work/*.notes.md`: the per-range notes, each with a "Compiler lessons" section. Section 3
  below gathers what they found; they still cite the old `F_xxxx`/`D_xxxx` address names
  (`docs/names.tsv` maps them to the readable names).

## 1. The order of work that got there

- **Get an identical link before writing any game C.** Every EXE was first rebuilt from shared
  modules plus generated MASM stand-ins (`tools/genasm.py`), and only then had its game code
  replaced by C, one range at a time. Each step was checked by a full rebuild, so the build
  never drifted and the data layout was checked from the start.
- **Identify the libraries first.** The startup and library came from a Lattice release between
  3.00g and 3.30 that could not be found. The startup was rewritten by hand and the library
  generated as assembly; `libmatch.py` showed 17 to 27 modules per EXE byte-identical to
  3.00g's LCS.LIB. The Origin library (47 modules) and the 73 Lattice modules are shared by all
  five EXEs, so finding them once (`xmap.py`) placed most of each new EXE.
- **The link order is the layout, and each EXE has its own.** LINK takes library modules in the
  order references resolve, in passes (game, then Origin, then the Lattice modules Origin needs).
  Data-only modules go where their data lies, and a module's code and data keep their relative
  order. Assembly modules have PARA DATA even when empty (DUNIQUE pads SPACE's data).
- **A layer added after the link gets a post-link step.** ULTIMA.EXE carries the remains of a
  protection envelope. `src/ultima/postlink.py` copies them from gamedata at build time and
  sets the header; the bytes are never committed.
- **Module cuts can be read from the data.** With `-cs`, a literal used in two modules is stored
  twice, so 345 distinct literals in order of first use showed that OUT was one module in the
  original. LINK word-aligns each module's DATA, so cuts go where the DATA offset is even.
- **Readable names come last, and only where they can be justified.** `tools/rename.py` with
  `docs/names.tsv` (855 names) renamed through the sources and `.syms` files; what could not be
  justified stayed an address name.

## 2. Limits of the period tools

- **LC1 runs out of memory at about 2250 lines** ("Not enough memory", a hard limit), so OUT's C
  is three modules (OUTA, OUTB, OUTC) where the original was one. Literals used in more than one
  part become named arrays defined in the first part that uses them.
- **MASM 3.00 runs out of memory above about 15 KB of code** in one module, so OUT's stand-in
  was split in three at arbitrary function entries.
- **Identifiers have 8 significant characters**, locals and members included; longer names that
  agree in the first 8 are a "duplicate declaration" (docs/NAMES.md).
- **K&R C only**: no prototypes.
- **MASM 3.00 needs CRLF** in .ASM files. `.gitattributes` keeps them byte for byte; Git Bash's
  `sed -i` drops the CRs.
- **DOSBox 0.74's autoexec overflows at about 4 KB**, so commands run from a batch file.

## 3. What Lattice C 3.10 does that a source must reproduce

MATCHING.md has the shapes learned on GEN. The notes files found many more on the other EXEs.
The ones that came up again and again:

- **Never add dummy locals to fill a frame.** Lattice reserves its own 2-byte temp slots at the
  bottom of the frame ([bp+0], sometimes more) for expression results held across calls,
  widened chars and spilled call results in argument lists. Declare only the locals that are
  used, in order (mo_12ec, ou_03e9, ou_2b6d, ou_4013, ou_6823, ou_7c31, sp_03e9, sp_2b7b). One
  exception: ULTIMA's F_0722, with one local and no calls, needed a dummy first local (ul_03e9).
- **Early `return;` gives an inline epilogue each time.** Where the original jumps to one shared
  epilogue, the source used nested if/else (mo_12ec, ou_03e9, ou_1769, ou_6823, ou_7c31).
- **Store order follows rules of its own.** Adjacent zero stores (`x = 0; y = 0;`) come out in
  reverse source order (ou_03e9, ou_5469, sp_03e9), and the optimizer delays stores, so try the
  statements the other way round.
- **Small spellings change the code**: `!x` against `x == 0`, `if (a)` against `if (a != 0)`,
  `a[i][0]` against `*a[i]`, `q[n++] = i` against `q[n] = i; n++;`, and `lo > c` against
  `c < lo` with unsigned chars (mo_03e9, mo_12ec, ou_1769, ou_4013, ou_5469, ou_6823, ou_7c31).
- **Casts on array arguments**: passing an array as `(int)D_2058` (or `(char *)` for a 3-D array)
  loads the address into AX first, as the original does; the bare name does not (mo_12ec,
  ou_03e9, ou_7c31, sp_03e9, sp_2b7b).
- **Switches**: the compare chain tests in reverse source order while case bodies stay in source
  order; four or more contiguous cases make a jump table; large sparse switches become a compare
  loop over a (value, address) table in reverse source order (mo_03e9, mo_12ec, ou_2b6d,
  ou_4013, ou_5469, sp_2b7b).
- **Struct types decide register reuse.** Two stores reuse AX/BX in a following call only when
  the targets are fields of one struct (ou_03e9); on the other hand, structs or arrays for a set
  of globals turn the register cache off entirely (sp_2b7b).
- **Calls within a file are resolved at compile time**, so the sizes of earlier functions must
  match before later ones compare: a 1-byte difference cascades (ou_2b6d).
- **Lattice does not fold every constant**: `x*2*5 + 0xA5 - 0x23 + 2` compiles as written
  (sp_03e9). An `ABS` macro reproduces the double evaluation the original shows (ou_1769,
  sp_03e9, sp_16d3).
- **`lc.py`'s target check catches wrong types**: WRONG TARGETS means the bytes match but a call
  or global resolves elsewhere. It found a record field misread as another (sp_03e9) and the
  order of chained stores (sp_16d3).

## 4. Time sinks

- **SPACE's `fightfrm` (F_3330) took about 150 variants.** The notes worked out Lattice's register
  cache (only the latest stored variable stays cached; any later store kills it; loads are never
  cached), and no statement order reproduced the original. It finally matched by copying the old
  position into the locals `dx`/`dy` first (`src/space/work/sp_3330_match.C`). When one function
  resists, move on and come back with a different source shape rather than reordering
  statements.
- **Tools that only run in one place.** In the cloud, building emu2 or downloading prebuilt
  binaries was blocked, so DOSBox from apt is the runner there; on Windows the tools need the
  venv's Python for capstone (HANDOFF.md, Conventions). Write down where each tool runs.

## 5. What is still open

- **The notes disagree on chained assignments.** mo_03e9, ou_7c31, sp_16d3 and sp_2b7b say
  `a = b = c = 0` stores the rightmost variable first; ou_4013 says the leftmost. Which holds
  (and whether it depends on the types or on what follows) is not settled.
- **The original LINK version is undetermined**: LINK 2.40, 3.00 and 3.05 give the same EXE.
- **Readable pass leftovers**: Lattice internals, unclear Origin routines and data, SPACE galaxy
  sub-fields and some OUT BSS blocks keep address names; the BSS in OUTBSS.C and SPBSS.C is
  small char arrays, not the real types; the work files and INTEGRATION.md still cite old names.
- **Almost nothing is checked in play**: docs/mechanics/verification.md confirms about 11 claims;
  the rest is from reading the code.
- **Add to this file as work goes on**, the way MATCHING.md grows: a lesson belongs here when it
  would change how the next decompilation is planned.
