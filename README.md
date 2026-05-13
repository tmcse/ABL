# ABL - Array-based language
ABL is an array-based, low-level programming language that operates on a linear array of cells (the "main" memory). Programs manipulate a cursor, a RAM register, and a stack to perform operations. ABL supports basic library import, making a library? Easy as pie. The language is interpreted by a Python-based minimal virtual machine. Whole thing is just an experiment.

## How It Works

ABL programs are flat arrays of tokens — numbers, strings, and instruction
names. There is no syntax tree, no parser beyond tokenization, no
distinction between "code" and "data."

### The Machine

| Register | Purpose |
|----------|---------|
| `ram`    | Accumulator — almost everything reads from or writes to here |
| `cursor` | Data pointer — points into the program array for `get`/`set`/math |
| `pc`     | Program counter — which instruction runs next |
| `stack`  | Data stack — `push`/`pop`/`swap`/`peek` |
| `sub_stack` | Return stack — for `call`/`ret`, cannot be corrupted by data ops |
| `cond`   | Comparison flag — set by `eq`/`lt`/`gt`/`ne`, read by `if` |

### Key Design Rules

- **Instructions have no arguments.** Operands come from `ram` or
  `main[cursor]`. `add` means `ram = ram + main[cursor]`. `call` needs
  the target address loaded into `ram` first.
- **Strings are literals.** Any token not recognized as an instruction is
  loaded into `ram` as a string. Quoted strings work too.
- **The program modifies itself.** `set` writes `ram` into `main[cursor]`.
  Code and data share the same space. Be careful.
- **No variables.** You have the stack, the program array, and `ram`.
  Nothing else. Build your own abstractions.


## Core Instructions

### I/O
| Instruction | Effect |
|-------------|--------|
| `print` | Print `ram` to console |
| `input` | Read console input into `ram` |
| `halt` | Stop execution |

### Stack
| Instruction | Effect |
|-------------|--------|
| `push` | Push `ram` onto data stack |
| `pop` | Pop data stack into `ram` |
| (Library: `extras`) | `peek`, `swap`, `stk` (stack depth) |

### Math (operates on `ram` and `main[cursor]`)
| Instruction | Effect |
|-------------|--------|
| `add` | `ram = ram + main[cursor]` (int+int) or concatenate (string) |
| `sub` | `ram = ram - main[cursor]` |
| `mul` | `ram = ram * main[cursor]` |
| `div` | `ram = ram / main[cursor]` |

### Comparisons (set `cond` flag)
| Instruction | Effect |
|-------------|--------|
| `eq` | `cond = (ram == main[cursor])` |
| `lt` | `cond = (ram < main[cursor])` |
| `gt` | `cond = (ram > main[cursor])` |
| `ne` | `cond = (ram != main[cursor])` |

### Flow Control
| Instruction | Effect |
|-------------|--------|
| `if` | Skip next instruction if `cond` is False |
| `call` | Call subroutine at address in `ram` |
| `ret` | Return from subroutine |

### Cursor Movement
| Instruction | Effect |
|-------------|--------|
| `frw` | Move cursor forward by 1 |
| `bck` | Move cursor backward by 1 |
| `source` | Set cursor to absolute address in `ram` |
| `get` | Load `main[cursor]` into `ram` |
| `set` | Store `ram` into `main[cursor]` |

### Type Conversion
| Instruction | Effect |
|-------------|--------|
| `str` | Convert `ram` to string |
| `int` | Convert `ram` to integer |

### Other
| Instruction | Effect |
|-------------|--------|
| `reset` | Set `ram` to `None` |
| `IMPORT` | Load a library (library name must be in `ram`) |



## Libraries

ABL has a minimal core. Extra features come through libraries loaded with
`IMPORT`. The library name must be in `ram` before calling `IMPORT`. ABL comes with 4 default libraries:

| Library | File | Provides |
|---------|------|----------|
| `extras` | `libs/extras.py` | `app`, `jmpa`, `xchg`, `stk`, `swap`, `peek` |
| `registers` | `libs/registers.py` | `getx`, `gety`, `ldx`, `ldy` (ramx/ramy access) |
| `display` | `libs/display.py` | 40×20 character display via Tkinter (`vdata`, `pokevram`, `drawvram`, `DISPLAY`, etc.) |
| `randoms` | `libs/randoms.py` | `rand`, `vrandct` (random number generation) |

However, feel free to make yours!
