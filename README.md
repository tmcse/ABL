# ABL — Array-Based Language
ABL is a minimal, concatenative, self-modifying programming language running
on a Python VM. Instructions take no arguments. Operands come from the
accumulator (`ram`) or the data cursor (`main[cursor]`). The program array is the
memory — code and data share the same space.
## Hello, World
```
'Hello, World!' print halt
```
## Quick Example
```
# Sum two numbers using the stack #
5 3 add print halt
```
## How It Works
ABL programs are flat arrays of tokens — numbers, strings, and instruction
names. There is no syntax tree, no parser beyond tokenization, no
distinction between "code" and "data." Unknown strings are loaded into
`ram` as literals. The program can modify itself at runtime via `set`.
### The Machine
| Register | Purpose |
|----------|---------|
| `ram` | Accumulator — most operations read from or write to here |
| `cursor` | Data pointer — points into the program array for `get`/`set`/math |
| `pc` | Program counter — which instruction runs next |
| `stack` | Data stack — `push`/`pop` |
| `sub_stack` | Return stack — for `call`/`ret`, cannot be corrupted by data ops |
| `cond` | Comparison flag — set by `eq`/`lt`/`gt`/`ne`, read by `if` |
| `ramx`, `ramy` | Extra registers (used by libraries) |
| `mode` | Execution mode — 0 (normal), 1 (trace) |
| `lib` | Library state dictionary — persistent storage for imported libraries |
### Key Design Rules
- **Instructions have no arguments.** Operands come from `ram` or
`main[cursor]`. `add` means `ram = ram + main[cursor]`. `call` needs
the target address in `ram` first.
- **Strings are literals.** Any token not matching an instruction is
loaded into `ram` as a string. Quoted strings work identically.
- **The program is the memory.** `set` writes `ram` into `main[cursor]`.
Code and data share the same space. Self-modifying code is normal.
- **No variables.** You have `ram`, the stack, the program array, and
library state. Build your own abstractions.
- **Labels are preprocessor symbols.** `@name` declares a label,
`$name` references it. Both are resolved before execution and do not
exist at runtime.
## Labels
Labels make ABL readable without changing the underlying array model.
```
@main
$greet call
halt
@greet
"Hello!" print
ret
```
- `@name` declares a label at that position. Removed before execution.
- `$name` references a label. Replaced with the address (integer).
- Labels can point to code or data.
- Forward references work (labels resolved in two passes).
## Comments
Enclosed in `#` markers. Removed before tokenization.
```
# This is a comment #
5 # inline comment # print
```
## Core Instructions
### I/O
| Instruction | Effect |
|-------------|--------|
| `print` | Print `ram` to console (with newline) |
| `input` | Read console input into `ram` |
| `halt` | Stop execution and display machine state |
| `sleep` | Pause execution (`ram` in hundredths of a second) |
### Stack
| Instruction | Effect |
|-------------|--------|
| `push` | Push `ram` onto data stack |
| `pop` | Pop data stack into `ram` |
### Math
(Operates on `ram` and `main[cursor]`)
| Instruction | Effect |
|-------------|--------|
| `add` | `ram = ram + main[cursor]` (int+int) or concatenate (string) |
| `sub` | `ram = ram - main[cursor]` |
| `mul` | `ram = ram * main[cursor]` |
| `div` | `ram = ram / main[cursor]` |
### Comparisons
(Set `cond` flag)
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
| `jump` | Unconditional jump to address in `ram` |
| `call` | Call subroutine at address in `ram` (saves return point) |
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
### System
| Instruction | Effect |
|-------------|--------|
| `reset` | Set `ram` to `None` |
| `MODE` | Set execution mode from `ram` (0 = normal, 1 = trace) |
| `IMPORT` | Load a library (library name must be in `ram`) |
## Execution Modes
Set via `MODE` instruction. The mode value is in `ram`.
| Mode | Name | Effect |
|------|------|--------|
| 0 | Normal | Default — errors print, no tracing |
| 1 | Trace | Print full machine state before every instruction |
## Standard Libraries
ABL has a minimal core. Extra features come through libraries loaded with
`IMPORT`. The library name must be in `ram` before calling `IMPORT`.
### Core Libraries (bundled with ABL)
| Library | Provides |
|---------|----------|
| `stdstring` | `print_nn` (print without newline), `char` (character at index), `length` (string length) |
| `stdbool` | `true`, `false`, `ifram` (if based on `ram` boolean) |
| `stdmem` | `allocate` (grow program array), `append` (add to end), `totalmem` (program size) |
### Library Context (New in 5.0)
Libraries can now maintain persistent state between calls. When a library
is imported, if it defines a `init_lib(lib)` function, that receives
the library context dictionary (`ctx["lib"]`). The library can store
configuration, open handles, counters, or any other state there. The core
never touches `ctx["lib"]` — it belongs entirely to libraries.
Libraries that don't need state simply omit `setup`. All existing libraries
remain compatible.
### Example: Using a Library
```
'stdstring' IMPORT
"Hello!" length print   # prints 6
```
## Running ABL
### CLI Runner
```
python abl_cli.py program.abl
python abl_cli.py -c "'Hello!' print halt"
```
### Import as Module
```python
from abl import parse_source, execute
main = parse_source("'Hello!' print halt")
execute(main)
```
### ABL IDE
A minimal Tkinter-based IDE is included (`abl_console.py`). Write code in the
left panel, output appears in the right panel. Run button executes the
program. `abl_ide2` represents a more complete and advanced IDE. Both is kept in main zip.
## Philosophy
- **No arguments.** Every instruction is a bare word. Data flows through
`ram`, the stack, and `main[cursor]`. You arrange data before each
operation.
- **The program is the memory.** `set` and `get` treat the program array
as readable and writable storage. Self-modifying code is natural.
- **Libraries, not bloat.** The core interpreter stays small. Everything
else is opt-in via `IMPORT`.
## License
MIT
