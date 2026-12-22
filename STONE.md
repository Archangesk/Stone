# Stone Programming Language (`v1.2`)

**Stone** is a 100% self-hosted, bare-metal programming language that translates source instructions **directly 1-to-1 into optimized native x86-64 binary machine code** and real memory instructions — with zero external compilers, linkers, virtual machines, or runtime dependencies.

Even `stone.exe` itself (26.5 KB) is written entirely in Stone ([stone.stone](stone.stone)) and compiles itself into a byte-for-byte identical native Windows binary.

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
```

---

## Architecture: Registers & Direct Memory

### 1. Registers (`r0` .. `r7`)
Stone gives you **8 general-purpose 64-bit hardware registers**, mapped directly to real x86-64 CPU registers:

| Stone Register | Hardware x86-64 Register | Notes |
|---|---|---|
| `r0` | `RBX` | Default exit code on `halt` |
| `r1` | `RSI` | General purpose |
| `r2` | `RDI` | General purpose |
| `r3` | `RBP` | General purpose |
| `r4` | `R12` | General purpose |
| `r5` | `R13` | General purpose |
| `r6` | `R10` | Preserved across I/O & `sys` calls |
| `r7` | `R11` | Preserved across I/O & `sys` calls |

*(Internally, `R15` holds the base pointer to Stone's 4 MiB flat RAM and `R14` holds the Windows `KERNEL32.dll` Import Address Table.)*

### 2. Flat 16 MiB RAM (`[address]`, `[reg]`, `[reg * 2|4|8 + offset]`)
Every Stone program gets **16 MiB of zeroed flat virtual RAM** (`0x000000` .. `0xFFFFFF`, zero bytes on disk in `.bss`):
- `0x000000 .. 0x007FFF` — 32 KiB clean scratch RAM for direct reads/writes
- `0x008000 .. 0x3FFFEF` — Static `data`/`bytes` + general RAM (`0x3FFFF0..0x3FFFFF` reserved for internal runtime state)
- `0x400000 .. 0xFFFFFF` — **12 MiB contiguous framebuffer arena** (holds a full 1920×1080 32-bit BGRA framebuffer with room to spare!)
- Every memory operand compiles to a **single real x86-64 memory instruction** relative to `R15` (automatically using compact 1-byte `disp8` when `-128..127`):
  - `[0x0100]` — Direct RAM offset (`[r15 + 0x0100]`)
  - `[r0]` / `[r0 + 8]` / `[r0 - 4]` — Register-indexed RAM offset
  - `[r0 * 4 + 0x400000]` — Hardware SIB scaled indexing (`*1`, `*2`, `*4`, `*8`) for 1-instruction RGBA pixel / qword array access!

---

## Complete Language Reference

### Comments & Literals
- Comments: `// ...`, `; ...`, or `# ...`
- Decimal integers: `42`, `-10`, `1_000_000`
- Hexadecimal: `0x2A`, `0xFF_00`
- Binary: `0b1010_0101`
- Characters: `'A'`, `'\n'`, `'\t'`, `'\r'`, `'\0'`, `'\\'`, `'\''`
- Compile-time expressions: `BASE + 8`, `0x200 - 4`

### Directives & Labels
| Syntax | Description |
|---|---|
| `const NAME = <expr>` | Define a compile-time constant |
| `org <addr>` | Set the next RAM address for `data` / `bytes` (default `0x8000`) |
| `data NAME = "text\n"` | Store a null-terminated string in RAM; defines `NAME` (RAM addr) and `NAME_len` |
| `bytes NAME = 0x10, 0b11, 42` | Store raw bytes in RAM; defines `NAME` (RAM addr) and `NAME_len` |
| `include "file.stone"` | Splice a relative `.stone` source module before Pass 1 (up to 4 nesting levels) |
| `subsystem gui` / `cui` | Emit Windows GUI (`2`, no console window) or Console (`3`, default) PE32+ executable |
| `my_label:` | Define a jump / function target |

### Data Movement & Memory Instructions
| Instruction | Description | Native x86-64 Translation |
|---|---|---|
| `set rD, imm` | Load 64-bit constant into register | `mov rD, imm32/imm64` |
| `mov rD, rS` | Copy register to register (also supports `mov rD, imm`, `mov rD, [mem]`, `mov [mem], rS`) | `mov rD, rS` |
| `load rD, [mem]` | Load 64-bit word from RAM | `mov rD, qword [r15 + ...]` |
| `store [mem], src` | Store 64-bit register or immediate into RAM | `mov qword [r15 + ...], src` |
| `loadb rD, [mem]` | Load 8-bit unsigned byte from RAM (zero-extended) | `movzx rD, byte [r15 + ...]` |
| `storeb [mem], src` | Store 8-bit byte (register or imm) into RAM | `mov byte [r15 + ...], src8` |
| `loadd rD, [mem]` | Load 32-bit unsigned dword from RAM | `mov rD_32, dword [r15 + ...]` |
| `stored [mem], src` | Store 32-bit dword into RAM | `mov dword [r15 + ...], src32` |
| `loadw rD, [mem]` / `storew [mem], src` | Load/store 16-bit unsigned word in RAM | `movzx` / `mov word [r15 + ...]` |
| `ptr rD, [mem]` | Get real 64-bit hardware virtual address of RAM slot | `lea rD, [r15 + ...]` |
| `peekb rD, rPtr` / `pokeb rPtr, rS` | Read/write 8-bit byte at any raw 64-bit hardware address | `movzx` / `mov byte [rPtr]` |
| `peekw rD, rPtr` / `pokew rPtr, rS` | Read/write 16-bit word (UTF-16 / headers) at any raw hardware address | `movzx` / `mov word [rPtr]` |
| `peekd rD, rPtr` / `poked rPtr, rS` | Read/write 32-bit dword (RGBA pixel) at any raw hardware address | `mov r32, [rPtr]` / `mov [rPtr], r32` |
| `peekq rD, rPtr` / `pokeq rPtr, rS` | Read/write 64-bit qword at any raw hardware address | `mov r64, [rPtr]` / `mov [rPtr], r64` |
| `fillb dst, val, cnt` / `filld` / `fillq` | Hardware ERMS bulk fill in Stone RAM (8/32/64-bit) | `rep stosb` / `rep stosd` / `rep stosq` |
| `blit dst, src, bytes` | Hardware ERMS bulk RAM-to-RAM copy | `rep movsb` |
| `cmove` / `cmovne` / `cmovl` / `cmovg rD, rS` | Branchless conditional register move (clamping/clipping) | `cmovcc rD, rS` |
| `push src` / `pop rD` | Push/pop on real hardware CPU stack | `push` / `pop` |
| `swap rA, rB` | Exchange two registers | `xchg rA, rB` |

### Arithmetic & Bitwise Instructions
| Instruction | Description |
|---|---|
| `add rD, src` / `sub rD, src` | 64-bit addition / subtraction (`src` = reg or imm) |
| `mul rD, src` | Signed 64-bit multiplication |
| `div rD, src` / `mod rD, src` | Signed 64-bit division quotient / remainder |
| `udiv rD, src` / `umod rD, src` | Unsigned 64-bit division quotient / remainder |
| `inc rD` / `dec rD` / `neg rD` | Increment, decrement, negate |
| `and rD, src` / `or rD, src` / `xor rD, src` / `not rD` | Bitwise logic |
| `shl rD, src` / `shr rD, src` / `sar rD, src` | Left shift, logical right shift, arithmetic right shift |

### 128-bit SSE2 Vector Instructions (`v0` .. `v7` -> `xmm0` .. `xmm7`)
| Instruction | Description | Native x86-64 Translation |
|---|---|---|
| `vload vD, rPtr` / `vstore rPtr, vS` | Load / store 16 bytes (4 BGRA pixels) from any raw pointer | `movdqu` |
| `vmovd vD, rS` / `vsplatd vD, vS` | Move 32-bit pixel into vector lane 0 / broadcast across all 4 lanes | `movd` / `pshufd ..., 0` |
| `vmov vD, vS` | Register-to-register 128-bit vector move | `movdqa` |
| `vpaddusb` / `vpsubusb` / `vpavgb vD, vS` | 16-way saturating byte add, sub, and 50/50 blend (alpha/HUD tint) | `paddusb` / `psubusb` / `pavgb` |
| `vpand` / `vpor` / `vpxor vD, vS` | 128-bit bitwise vector logic | `pand` / `por` / `pxor` |
| `vfill4 rPtr, vColor, vecCount` | 64-byte cache-line unrolled 128-bit SSE2 bulk fill + 16B tail | 4× `movdqu` loop |
| `vcopy4 rDstPtr, rSrcPtr, byteLen` | 128-bit SSE2 streaming copy (with clean scalar tail) | `rep movsb` (ERMS) |

### Control Flow
| Instruction | Description |
|---|---|
| `cmp rD, src` | Compare and set hardware `RFLAGS` |
| `jmp label` | Unconditional jump (`E9 rel32`) |
| `je` / `jz`, `jne` / `jnz` | Jump if equal/zero or not equal/zero |
| `jl`, `jle`, `jg`, `jge` | Signed comparisons |
| `jb`, `jbe`, `ja`, `jae` | Unsigned comparisons |
| `call label` / `ret` | Hardware subroutine call & return (`E8 rel32` / `C3`) |

### Output, Bare-Metal Binary & OS Calls
| Instruction | Description |
|---|---|
| `print x` / `printn x` | Print signed 64-bit decimal (with / without newline) |
| `printx x` | Print hexadecimal (`0x...`) + newline |
| `printb x` | Print binary (`0b...`) + newline |
| `putc x` | Print single ASCII character |
| `prints addr` | Print null-terminated string from Stone RAM |
| `halt [code]` | Stop program and return exit code (defaults to `r0`) |
| `nop` | Hardware no-op (`0x90` / `10010000`) |
| `raw 0x48, 0x83, ...` | Emit literal hex/decimal/binary machine-code bytes directly into RAM |
| `bin 10010000 ...` | Emit literal raw `0`/`1` binary bits directly into RAM |
| `rdtsc rD` | Read 64-bit CPU hardware cycle counter (zero OS overhead) |
| `fnptr rD, label` | Load RIP-relative hardware address of label |
| `cbwrap rDstPtr, label` | Allocate RWX Win64→Stone callback trampoline (`WndProc`, hooks) preserving `R15`/`R14` |
| `sys <slot>` | Invoke Windows `KERNEL32.dll` IAT slot `0..12` (`r0..r6` -> args, return -> `r0`) |
| `callwin rFnPtr` | Invoke any dynamic Win64 DLL function pointer (up to 7 args in `r0..r6`) |
| `callwinx rFnPtr, rArgBuf` | Invoke any Win64 DLL or COM vtable function with up to 14 args in RAM `[rArgBuf + 0..104]` |
| `jitcall rCode, rRam` | Jump directly into executable RAM (`rCode`) with Stone RAM (`rRam`) |

#### `sys` Win32 Slots
`0` = `ExitProcess`, `1` = `GetStdHandle`, `2` = `WriteFile`, `3` = `ReadFile`, `4` = `CreateFileA`, `5` = `CloseHandle`, `6` = `GetCommandLineA`, `7` = `VirtualAlloc`, `8` = `VirtualFree`, `9` = `LoadLibraryA`, `10` = `GetProcAddress`, `11` = `QueryPerformanceCounter`, `12` = `QueryPerformanceFrequency`.

---

## Shipped Applications (100% Pure Stone)

### 1. Stone-View (`viewer\stone-view.exe`, 22 KB) — Native Picture & Video Viewer
Built from 4 modular Stone source files (`viewer\stone_view.stone`, `win32.stone`, `decoders.stone`, `render.stone`):
- **Pure Stone zero-COM fast-path decoders:** `BMP` (24/32-bit, SSE2 row blit), `PPM` (`P6`), and `QOI` (full lossless Quite OK Image).
- **Direct COM hardware decoders (lazy-loaded):** Windows WIC (`PNG`, `JPG`, `GIF`, `WEBP`, `TIFF`, `ICO`) and Media Foundation GPU video (`MP4`/H.264/HEVC, `MOV`, `MKV`, `AVI`, `WMV` up to 4K+).
- **128-bit SSE2 Viewport & HUD:** Direct `CreateDIBSection` 32-bit BGRA surface blitter (`vfill4`/`vcopy4`/`vpavgb`), fixed-point DDA zoom with SSE2 row-reuse cache, and translucent live telemetry HUD.

```powershell
# Launch interactive GUI viewer
.\viewer\stone-view.exe path\to\photo_or_video.mp4

# Rebuild viewer from pure Stone source
.\stone.exe build viewer\stone_view.stone viewer\stone-view.exe

# Run headless decode + SSE2 render benchmark & pixel checksum
.\viewer\stone-view.exe --verify path\to\image.png | Out-String
```

**Controls:** `O` / Drag & Drop (open) · `Wheel` / `+` `-` (zoom toward cursor) · `Left-Drag` / `Arrows` (pan) · `0` (fit) · `1` (100% 1:1 native SSE2) · `Space` (play/pause) · `R` (restart video) · `H` (toggle HUD) · `Esc` (quit).

### 2. Stone-Audit (`viewer\stone-audit.exe`, 38 KB) — Automated Self-Test & Hardware Perf Suite
100% pure-Stone self-verification harness covering v1.2 ISA/ABI tests, Stage-1 == Stage-2 compiler fixed point, bit-exact pixel checksums (BMP-24/32, PPM, QOI, WIC PNG/JPG, GPU NV12 video), odd-dimension (`137×93`) & corrupt-input resilience, extreme clipping surface checksums, and `rdtsc` + `QPC` hardware benchmarks:
```powershell
.\viewer\stone-audit.exe
```

### 3. Stone-Patch (`tools\stone-patch.exe`, 6 KB) — Native Binary & PE Inspector / Patcher
```powershell
.\tools\stone-patch.exe info stone.exe
.\tools\stone-patch.exe dump stone.exe 0x0 80
.\tools\stone-patch.exe find stone.exe 4B45524E454C3332
```
