# Stone Programming Language (`v1.3`)

**Stone** is a 100% self-hosted, bare-metal programming language that translates source instructions **directly 1-to-1 into optimized native x86-64 binary machine code** and real memory instructions — with zero external compilers, linkers, virtual machines, or runtime dependencies.

Even `stone.exe` itself (29 KB) is written entirely in Stone ([stone.stone](stone.stone)) and compiles itself into a byte-for-byte identical native Windows binary.

---

## Quick Start

Open PowerShell inside this folder:

```powershell
# 1. Translate to binary directly in executable RAM and run immediately
.\stone.exe run examples\hello.stone

# Shortcut (same as `run`):
.\stone.exe examples\hello.stone

# 2. Inspect the exact 1-to-1 binary (0s & 1s) and hex machine code for every line!
.\stone.exe inspect examples\memory.stone

# 3. Compile to a standalone native Windows .exe (no dependencies!)
.\stone.exe build examples\fibonacci.stone fibonacci.exe
.\fibonacci.exe

# 4. Emit raw x86-64 machine-code bytes (.bin)
.\stone.exe bin examples\raw_binary.stone raw_binary.bin

# 5. Recompile Stone itself from its own source code!
.\stone.exe build stone.stone stone_new.exe

# 6. Test everything: compiler, decoders, renderer, patcher, speed
.\viewer\stone-audit.exe
```

A program with a mistake is refused with file, line, reason and the line itself. Nothing is written and the exit code is 1 (`run` otherwise returns the exit code of your program):

```text
Stone error (viewer\win32.stone:120): Unknown instruction: lod
    lod r0, [0x0100]
```

If a program crashes while it runs, `run` names the line too, and shows the registers at that moment:

```text
Stone error (sum.stone:13): Program crashed here: access violation
    peekb r3, r1
    r0 = 0xA    r1 = 0xAA80000000000000    r2 = 0x0    r3 = 0x4
    r4 = 0x0    r5 = 0x0    r6 = 0x0    r7 = 0x0
```

A finished `.exe` that crashes only returns Windows' error code (such as `0xC0000005`): start its source with `run` to see where.

File names may contain any Unicode character. While another program holds the output file open, Stone keeps trying for half a second before it gives up.

---

## Architecture: Registers & Direct Memory

### 1. Registers (`r0` .. `r7`)
Stone gives you **8 general-purpose 64-bit hardware registers**, mapped directly to real x86-64 CPU registers:

| Stone Register | Hardware x86-64 Register | Notes |
|---|---|---|
| `r0` | `RBX` | Result of `sys` / `callwin` / `callwinx`, default exit code on `halt` |
| `r1` | `RSI` | General purpose |
| `r2` | `RDI` | General purpose |
| `r3` | `RBP` | General purpose |
| `r4` | `R12` | General purpose |
| `r5` | `R13` | General purpose |
| `r6` | `R10` | General purpose |
| `r7` | `R11` | General purpose |

- Printing changes no register. Windows calls change only `r0`: `r1` .. `r7` survive.
- Windows functions with a 32-bit result (`BOOL`, `HRESULT`, `UINT`) leave garbage in the upper half of `r0`: `and r0, 0xFFFFFFFF` before comparing it.
- **Flags:** `add`, `sub`, `and`, `or`, `xor`, `cmp`, `inc`, `dec`, `neg` and shifts set them like the processor does. `set`, `mov`, `load*`, `store*`, `ptr`, `lea`, `push`, `pop`, `not` and `cmov*` leave them alone, so they may stand between a `cmp` and its jump. After `mul`, `div`, `mod`, `udiv` and `umod` they mean nothing.

*(Internally, `R15` holds the base pointer to Stone's 16 MiB flat RAM, `R14` holds the Windows `KERNEL32.dll` Import Address Table, and `RAX`, `RCX`, `RDX`, `R8`, `R9` are scratch registers of the generated code.)*

### 2. Flat 16 MiB RAM (`[address]`, `[reg]`, `[reg * 2|4|8 + offset]`)
Every Stone program gets **16 MiB of zeroed flat virtual RAM** (`0x000000` .. `0xFFFFFF`, zero bytes on disk in `.bss`):
- `0x000000 .. 0x007FFF` — 32 KiB clean scratch RAM for direct reads/writes
- `0x008000 .. 0x3FFFEF` — Static `data`/`bytes` + general RAM (`0x3FFFF0..0x3FFFFF` reserved for internal runtime state)
- `0x400000 .. 0xFFFFFF` — **12 MiB contiguous framebuffer arena** (holds a full 1920×1080 32-bit BGRA framebuffer with room to spare!)
- Every memory operand compiles to a **single real x86-64 memory instruction** relative to `R15` (automatically using compact 1-byte `disp8` when `-128..127`):
  - `[0x0100]` — Direct RAM offset (`[r15 + 0x0100]`)
  - `[r0]` / `[r0 + 8]` / `[r0 - 4]` — Register-indexed RAM offset
  - `[r0 * 4 + 0x400000]` — Hardware SIB scaled indexing (`*1`, `*2`, `*4`, `*8`) for 1-instruction RGBA pixel / qword array access!

### 3. Raw Pointers (`rP`, `rP + rI * 2|4|8 + offset`)
`peek*`, `poke*`, `lea` and all vector loads and stores take real 64-bit addresses, written without brackets. The full x86-64 addressing mode is available, so walking through pixels needs no address arithmetic: `peekd r0, r1 + r2 * 4 - 16`, `vload v0, r1 + r3`.

---

## Complete Language Reference

### Comments, Literals & Limits
- Comments: `// ...`, `; ...`, or `# ...`
- Decimal integers: `42`, `-10`, `1_000_000`
- Hexadecimal: `0x2A`, `0xFF_00`
- Binary: `0b1010_0101`
- Characters: `'A'`, `'\n'`, `'\t'`, `'\r'`, `'\0'`, `'\\'`, `'\''`, `'\"'`
- Compile-time expressions with `+` and `-`: `BASE + 8`, `0x200 - 4`, `-SIZE`
- Constants, `data` and `bytes` are defined above their first use; labels may be used anywhere. Every name exists once.
- Names have at most 55 characters (`data` / `bytes`: 51, because `_len` is added)
- Per program: 512 KB of source including all includes, 256 KB of static data, 1 MB of machine code, 4096 labels, 4096 constants

### Directives & Labels
| Syntax | Description |
|---|---|
| `const NAME = <expr>` | Define a compile-time constant |
| `org <addr>` | Set the next RAM address for `data` / `bytes` (default `0x8000`) |
| `data NAME = "text\n"` | Store a null-terminated string in RAM; defines `NAME` (RAM addr) and `NAME_len` (without the terminator). Escapes: `\n` `\t` `\r` `\0` `\\` `\"` `\'` |
| `bytes NAME = 0x10, 0b11, 'A', -1` | Store raw bytes in RAM; defines `NAME` (RAM addr) and `NAME_len` |
| `include "file.stone"` | Splice in a `.stone` source module, relative to the file that includes it (up to 4 nesting levels) |
| `subsystem gui` / `cui` | Emit Windows GUI (`2`, no console window) or Console (`3`, default) PE32+ executable |
| `my_label:` | Define a jump / function target |

### Data Movement & Memory Instructions
`src` is a register or a constant of any size up to 64 bits. `ptr` is a raw pointer operand (see above).

| Instruction | Description | Native x86-64 Translation |
|---|---|---|
| `set rD, imm` | Load 64-bit constant into register | shortest of `xor r32, r32` / `mov` with imm32 or imm64 |
| `mov rD, rS` | Copy register to register (also supports `mov rD, imm`, `mov rD, [mem]`, `mov [mem], rS`) | `mov rD, rS` |
| `load rD, [mem]` | Load 64-bit word from RAM | `mov rD, qword [r15 + ...]` |
| `store [mem], src` | Store 64-bit register or immediate into RAM | `mov qword [r15 + ...], src` |
| `loadb rD, [mem]` | Load 8-bit unsigned byte from RAM (zero-extended) | `movzx rD, byte [r15 + ...]` |
| `storeb [mem], src` | Store 8-bit byte (register or imm) into RAM | `mov byte [r15 + ...], src8` |
| `loadd rD, [mem]` | Load 32-bit unsigned dword from RAM | `mov rD_32, dword [r15 + ...]` |
| `stored [mem], src` | Store 32-bit dword into RAM | `mov dword [r15 + ...], src32` |
| `loadw rD, [mem]` / `storew [mem], src` | Load/store 16-bit unsigned word in RAM | `movzx` / `mov word [r15 + ...]` |
| `ptr rD, [mem]` | Get real 64-bit hardware virtual address of RAM slot | `lea rD, [r15 + ...]` |
| `lea rD, ptr` | Address arithmetic in one instruction, flags untouched: `lea r0, r1 + r2 * 8 - 5` | `lea rD, [...]` |
| `peekb rD, ptr` / `pokeb ptr, src` | Read/write 8-bit byte at any raw 64-bit hardware address | `movzx` / `mov byte [ptr]` |
| `peekw rD, ptr` / `pokew ptr, src` | Read/write 16-bit word (UTF-16 / headers) at any raw hardware address | `movzx` / `mov word [ptr]` |
| `peekd rD, ptr` / `poked ptr, src` | Read/write 32-bit dword (RGBA pixel) at any raw hardware address | `mov r32, [ptr]` / `mov [ptr], r32` |
| `peekq rD, ptr` / `pokeq ptr, src` | Read/write 64-bit qword at any raw hardware address | `mov r64, [ptr]` / `mov [ptr], r64` |
| `fillb dst, val, cnt` / `filld` / `fillq` | Hardware ERMS bulk fill in Stone RAM (8/32/64-bit) | `rep stosb` / `rep stosd` / `rep stosq` |
| `blit dst, src, bytes` | Hardware ERMS bulk RAM-to-RAM copy | `rep movsb` |
| `cmove` / `cmovne` / `cmovl` / `cmovle` / `cmovg` / `cmovge rD, rS` | Branchless conditional register move (clamping/clipping), signed | `cmovcc rD, rS` |
| `cmovb` / `cmovbe` / `cmova` / `cmovae rD, rS` | The same after an unsigned comparison | `cmovcc rD, rS` |
| `push src` / `pop rD` | Push/pop on real hardware CPU stack | `push` / `pop` |
| `swap rA, rB` | Exchange two registers | `xchg rA, rB` |
| `bswap rD` / `bswapd rD` | Reverse the 8 / lower 4 bytes (big-endian file formats) | `bswap` |

### Arithmetic & Bitwise Instructions
| Instruction | Description |
|---|---|
| `add rD, src` / `sub rD, src` | 64-bit addition / subtraction (`src` = reg or imm) |
| `mul rD, src` | Signed 64-bit multiplication |
| `div rD, src` / `mod rD, src` | Signed 64-bit division quotient / remainder |
| `udiv rD, src` / `umod rD, src` | Unsigned 64-bit division quotient / remainder |
| `inc rD` / `dec rD` / `neg rD` | Increment, decrement, negate |
| `and rD, src` / `or rD, src` / `xor rD, src` / `not rD` | Bitwise logic |
| `shl rD, src` / `shr rD, src` / `sar rD, src` | Left shift, logical right shift, arithmetic right shift (constants: `0..63`) |

Multiplying, dividing and taking remainders by a **constant** never costs a `div`: Stone emits shifts, `lea`, or a multiplication with the reciprocal, exact for every 64-bit value. Division by the constant `0` is a compile error.

### 128-bit SSE2 Vector Instructions (`v0` .. `v15` -> `xmm0` .. `xmm15`)
Windows calls may overwrite `v0` .. `v5`; `v6` .. `v15` survive them. All instructions are plain SSE2 except the three marked SSSE3 (ask `cpuid` first).

| Instruction | Description | Native x86-64 Translation |
|---|---|---|
| `vload vD, ptr` / `vstore ptr, vS` | Load / store 16 bytes (4 BGRA pixels) from any raw pointer | `movdqu` |
| `vloadd` / `vloadq vD, ptr` | Load 4 / 8 bytes, the rest of `vD` becomes 0 | `movd` / `movq` |
| `vstored` / `vstoreq ptr, vS` | Store the lowest 4 / 8 bytes | `movd` / `movq` |
| `vmovd` / `vmovq vD, rS` or `rD, vS` | Move 32 / 64 bits between a register and vector lane 0 | `movd` / `movq` |
| `vmov vD, vS` / `vsplatd vD, vS` | Register-to-register move / broadcast lane 0 across all 4 lanes | `movdqa` / `pshufd ..., 0` |
| `vpand` / `vpandn` / `vpor` / `vpxor vD, vS` | 128-bit bitwise vector logic (`vpandn` = `~vD & vS`) | `pand` / `pandn` / `por` / `pxor` |
| `vpaddb` / `vpaddw` / `vpaddd` / `vpaddq`, `vpsubb` / `vpsubw` / `vpsubd` / `vpsubq` | Add / subtract 8, 16, 32 or 64-bit lanes | `paddb` ... `psubq` |
| `vpaddusb` / `vpsubusb`, `vpaddusw` / `vpsubusw`, `vpaddsw` / `vpsubsw` | Saturating add / subtract: unsigned bytes, unsigned words, signed words | `paddusb` ... `psubsw` |
| `vpavgb` / `vpavgw` | Rounded average (50/50 blend, alpha/HUD tint) | `pavgb` / `pavgw` |
| `vpminub` / `vpmaxub`, `vpminsw` / `vpmaxsw` | Minimum / maximum of unsigned bytes, signed words | `pminub` ... `pmaxsw` |
| `vpmullw`, `vpmulhw` / `vpmulhuw` | 16-bit multiply: low half, high half signed / unsigned | `pmullw` / `pmulhw` / `pmulhuw` |
| `vpmuludq` | Unsigned 32 × 32 = 64-bit multiply of lanes 0 and 2 | `pmuludq` |
| `vpmaddwd` | Multiply signed words, add neighbours into 32-bit lanes | `pmaddwd` |
| `vpmaddub`, `vpmulhrs` | SSSE3: unsigned `vD` × signed `vS` bytes, neighbours added; rounded 1.15 fixed-point multiply | `pmaddubsw` / `pmulhrsw` |
| `vpsadbw` | Sum of absolute byte differences per 8 bytes | `psadbw` |
| `vpcmpeqb` / `vpcmpeqw` / `vpcmpeqd`, `vpcmpgtb` / `vpcmpgtw` / `vpcmpgtd` | Compare lanes (equal / signed greater): all bits 1 or 0 | `pcmpeqb` ... `pcmpgtd` |
| `vpsllw` / `vpslld` / `vpsllq`, `vpsrlw` / `vpsrld` / `vpsrlq`, `vpsraw` / `vpsrad vD, count` | Shift every lane by a constant | `psllw` ... `psrad` |
| `vpslldq` / `vpsrldq vD, count` | Shift the whole register by `count` bytes | `pslldq` / `psrldq` |
| `vunpcklb` / `vunpcklw` / `vunpckld` / `vunpcklq`, `vunpckhb` / `vunpckhw` / `vunpckhd` / `vunpckhq` | Interleave the lower / upper halves (widening bytes to words, transposing) | `punpcklbw` ... `punpckhqdq` |
| `vpackus` / `vpackss` / `vpackssd` | Narrow with saturation: words to unsigned / signed bytes, dwords to signed words | `packuswb` / `packsswb` / `packssdw` |
| `vpshufd` / `vpshuflw` / `vpshufhw vD, vS, order` | Reorder dwords / lower words / upper words by constant | `pshufd` / `pshuflw` / `pshufhw` |
| `vpshufb vD, vS` | SSSE3: pick 16 bytes of `vD` by the indices in `vS` (bit 7 set = 0) | `pshufb` |
| `vmaskb rD, vS` | Top bit of each byte as a 16-bit mask | `pmovmskb` |
| `vfill4 rPtr, vColor, vecCount` | 64-byte cache-line unrolled 128-bit SSE2 bulk fill + 16B tail | 4× `movdqu` loop |
| `vcopy4 rDstPtr, rSrcPtr, byteLen` | Bulk copy between raw pointers, any length | `rep movsb` (ERMS) |

### Control Flow
| Instruction | Description |
|---|---|
| `cmp rD, src` | Compare and set hardware `RFLAGS` |
| `jmp label` | Unconditional jump (`EB rel8` or `E9 rel32`, whichever fits) |
| `je` / `jz`, `jne` / `jnz` | Jump if equal/zero or not equal/zero |
| `jl`, `jle`, `jg`, `jge` | Signed comparisons |
| `jb`, `jbe`, `ja`, `jae` | Unsigned comparisons |
| `js`, `jns` | Jump if the last result was negative / not negative |
| `call label` / `ret` | Hardware subroutine call & return (`E8 rel32` / `C3`) |

**Small loops and functions:** the processor fetches code in lines of 64 bytes. Reaching from one line into the next can double the time of a small loop, and costs a small function about one cycle per call. So Stone keeps loops and functions of up to 64 bytes within a single line, with a few bytes of `nop` in front of the label where necessary. `inspect` lists them as filler.

### Output, Bare-Metal Binary & OS Calls
| Instruction | Description |
|---|---|
| `print x` / `printn x` | Print signed 64-bit decimal (with / without newline) |
| `printx x` | Print hexadecimal (`0x...`) + newline |
| `printb x` | Print binary (`0b...`) + newline |
| `putc x` | Print single ASCII character |
| `prints addr` | Print null-terminated string from Stone RAM |
| `halt [code]` | Stop program and return exit code (defaults to `r0`) |
| `nop` / `pause` | Hardware no-op (`0x90` / `10010000`) / spin-wait hint |
| `raw 0x48, 0x83, ...` | Emit literal hex/decimal/binary machine-code bytes directly into RAM |
| `bin 10010000 ...` | Emit literal raw `0`/`1` binary bits directly into RAM |
| `rdtsc rD` | Read 64-bit CPU hardware cycle counter (zero OS overhead) |
| `cpuid [mem], leaf[, subleaf]` | Ask the processor for its features: `EAX`, `EBX`, `ECX`, `EDX` as four dwords |
| `fnptr rD, label` | Load RIP-relative hardware address of label |
| `cbwrap rDstPtr, label` | Allocate RWX Win64→Stone callback trampoline (`WndProc`, hooks): arguments arrive in `r0..r3`, `r0` is the result, every register Windows expects unchanged is preserved. `0` = out of memory |
| `sys <slot>` | Invoke Windows `KERNEL32.dll` IAT slot `0..12` (`r0..r6` -> args, return -> `r0`) |
| `callwin rFnPtr` | Invoke any dynamic Win64 DLL function pointer (up to 7 args in `r0..r6`) |
| `callwinx rFnPtr, rArgBuf` | Invoke any Win64 DLL or COM vtable function with up to 14 args in RAM `[rArgBuf + 0..104]` |
| `jitcall rCode, rRam` | Jump directly into executable RAM (`rCode`) with Stone RAM (`rRam`) |

#### `sys` Win32 Slots
`0` = `ExitProcess`, `1` = `GetStdHandle`, `2` = `WriteFile`, `3` = `ReadFile`, `4` = `CreateFileA`, `5` = `CloseHandle`, `6` = `GetCommandLineA`, `7` = `VirtualAlloc`, `8` = `VirtualFree`, `9` = `LoadLibraryA`, `10` = `GetProcAddress`, `11` = `QueryPerformanceCounter`, `12` = `QueryPerformanceFrequency`.

---

## Shipped Applications (100% Pure Stone)

### 1. Stone-View (`viewer\stone-view.exe`, 24 KB) — Native Picture & Video Viewer
Built from 4 modular Stone source files (`viewer\stone_view.stone`, `win32.stone`, `decoders.stone`, `render.stone`):
- **Pure Stone zero-COM fast-path decoders:** `BMP` (24/32-bit, SSE2), `PPM` (`P6`), and `QOI` (full lossless Quite OK Image). Every size and offset is checked against the file before memory is requested.
- **Direct COM hardware decoders (lazy-loaded):** Windows WIC (`PNG`, `JPG`, `GIF`, `WEBP`, `TIFF`, `ICO`) and Media Foundation GPU video (`MP4`/H.264/HEVC, `MOV`, `MKV`, `AVI`, `WMV` up to 4K+).
- **Video without waiting:** the GPU copies the next frame while the current one is on screen. NV12 becomes BGRA in 128-bit integer arithmetic, bit-exact to the scalar formula, with the matrix (BT.601 / BT.709) and range the file asks for.
- **128-bit SSE2 Viewport & HUD:** Direct `CreateDIBSection` 32-bit BGRA surface blitter (`vfill4`/`vcopy4`/`vpavgb`), fixed-point DDA zoom with SSE2 row-reuse cache, and translucent live telemetry HUD.
- **Idle means idle:** no polling. The viewer sleeps until a message arrives or the next frame is due, and draws nothing while minimised.
- A file that cannot be opened is named in the HUD, and what was open stays open. File names may contain any Unicode character.

```powershell
# Launch interactive GUI viewer
.\viewer\stone-view.exe path\to\photo_or_video.mp4

# Rebuild viewer from pure Stone source
.\stone.exe build viewer\stone_view.stone viewer\stone-view.exe

# Run headless decode + SSE2 render benchmark & pixel checksum (exit code 1 if the file cannot be decoded)
.\viewer\stone-view.exe --verify path\to\image.png | Out-String
```

**Controls:** `O` / Drag & Drop (open) · `Wheel` / `+` `-` (zoom toward cursor) · `Left-Drag` / `Arrows` (pan) · `0` (fit) · `1` (100% 1:1 native SSE2) · `Space` (play/pause) · `R` (restart video) · `H` (toggle HUD) · `Esc` (quit).

### 2. Stone-Audit (`viewer\stone-audit.exe`, 49.5 KB) — Automated Self-Test & Hardware Perf Suite
100% pure-Stone self-verification harness. Start it in this folder. It takes a few seconds, removes its own test files, and returns exit code 1 if anything fails:
```powershell
.\viewer\stone-audit.exe [scratch_folder]
```
1. **Compiler ISA & Win64 ABI:** every operand kind, all 64 vector operations, constant division against the processor's own, flags, callbacks, the place of small loops and functions
2. **Compiler:** Stage-1 == Stage-2 fixed point, shipped `.exe` files match their sources, invalid programs refused with file and line, tricky ones compiled right, a crash reported with its line
3. **Decoders:** bit-exact pixel checksums (BMP-24/32, PPM, QOI, WIC PNG/JPG, GPU NV12 video), every width from 1 to 130
4. **Malformed input:** 12,000 damaged files that end right in front of an inaccessible page, impossible sizes, handle, memory and texture leaks
5. **Renderer:** SSE2 against scalar reference code for every possible YUV value and 2,000 random views, extreme clipping, surface checksums
6. **Stone-Patch:** search, in-place writes, refused offsets
7. **Hardware benchmarks:** `rdtsc` + `QPC`

Should a test crash the audit itself, that counts as a failure and is reported with the address of the instruction.

Tests whose files are not on this computer are listed as `[SKIP]`. For the PNG and JPG tests, let `.\viewer\stone-audit.exe --gen-only <scratch_folder>` write `audit_ref_24.bmp`, and save it with any other program as `audit_ref.png` and `audit_ref.jpg` in the same folder.

### 3. Stone-Patch (`tools\stone-patch.exe`, 6.5 KB) — Native Binary & PE Inspector / Patcher
```powershell
.\tools\stone-patch.exe info stone.exe
.\tools\stone-patch.exe dump stone.exe 0x0 80
.\tools\stone-patch.exe find stone.exe 4B45524E454C3332
.\tools\stone-patch.exe patch copy_of_a_file.bin 0x40 9090
```
Files may have any size. `patch` changes only the given bytes in place; if they do not lie inside the file, it refuses with exit code 1 and leaves the file alone.

---

## New in v1.3

**Language:** `v8` .. `v15` and 63 more vector instructions, raw pointers with index and offset, `lea`, immediates for `poke*`, `js` / `jns`, six more `cmov` conditions, `bswap`, `bswapd`, `cpuid`, `pause`, `-CONST`.

**Generated code:** shortest jumps, small loops and functions within one 64-byte line, `set rD, 0` as a short `xor` wherever the flags are not needed afterwards, no `div` for constants, and runtime routines only where they are used. Executables load at a random address (ASLR), and `run` executes from memory that can no longer be written.

**Compiler:** `run` reports in which line a program crashed, file names may contain any Unicode character, and an output file that is briefly locked (virus scanners do that) no longer fails the build.

**Now refused instead of silently miscompiled:** duplicate names and labels, unknown escapes, numbers that do not fit, empty or surplus operands, addresses outside the RAM, static data over the reserved `0x3FFFF0..0x3FFFFF`, unknown `sys` slots, shift counts above 63, and an output file that would overwrite the source.

**Bootstrapping:** `stone.stone` itself uses only v1.2 syntax, so a v1.2 `stone.exe` can always build it. The result needs one more round to reach the fixed point: `stone.exe` (v1.2) → stage 1 → stage 2 == stage 3.
