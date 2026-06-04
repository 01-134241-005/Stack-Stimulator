# Stack Runner — Register Stack Simulator

A desktop teaching tool that simulates a small CPU with an **8-slot stack**, **four registers (A–D)**, and **assembly-style instructions**. Run instructions step by step and see the stack, registers, flags, and micro-operations update in real time.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![GUI](https://img.shields.io/badge/GUI-CustomTkinter-green.svg)

---

## Features

- **Visual stack memory** — 8 slots with stack pointer (SP) highlighting the top
- **CPU registers** — A, B, C, D for holding values off the stack
- **Status flags** — EMPTY, FULL, ZERO, ERROR
- **Single-step or program mode** — run one instruction or a full mini-program
- **Instruction trace** — before/after snapshots and micro-operation breakdown
- **Built-in demos** — Addition, Register Multiply, Stack Checks, Call Frame
- **Error handling** — stack overflow/underflow, divide-by-zero, invalid operands

---

## Requirements

- Python 3.8 or newer
- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)

---

## Quick Start (Windows)

1. Open a terminal in the `stack-simulator` folder.
2. Double-click **`run.bat`**, or run:

```bash
pip install -r requirements.txt
python stack_simulator.py
```

---

## Manual Installation

```bash
cd stack-simulator
pip install customtkinter
python stack_simulator.py
```

---

## Building a Standalone `.exe` (Optional)

Requires [PyInstaller](https://pyinstaller.org/):

```bash
pip install pyinstaller
pyinstaller StackSimulator.spec
```

The executable is created as `dist/StackSimulator.exe` (windowed app, no console). PyInstaller may create temporary `build/` and `dist/` folders during packaging; these are not part of the source project.

---

## Project Structure

```
stack-simulator/
├── stack_simulator.py    # Main application (GUI + CPU simulator)
├── run.bat               # Install deps and launch (Windows)
├── requirements.txt      # Python dependencies
├── StackSimulator.spec   # PyInstaller config (optional, for .exe build)
└── README.md             # This file
```

---

## How to Use

### Single instruction

1. Type an instruction in **Instruction Console** (e.g. `PUSH 5`, `ADD`, `ISEMPTY`).
2. Press **Enter** or click **Run Step**.
3. Read the **What Happened Behind the Instruction** panel for the result and before/after state.

### Mini program

1. Enter multiple lines in **Mini Program Runner** (one instruction per line).
2. Click **Load Program** → **Step Program** (one line at a time) or **Run All**.
3. Use **Reset CPU** to clear the stack and restart.

### Quick buttons

Use the colored shortcut buttons (PUSH 5, POP A, PEEK, ADD, etc.) to fill the instruction box quickly.

### Classroom examples

Click a demo under **Classroom Examples** on the right to load a sample program and description.

---

## Instruction Set

| Instruction | Operand | Description |
|-------------|---------|-------------|
| `PUSH` | number or register | Push value onto stack |
| `POP` | A, B, C, or D | Pop top into register |
| `LOAD` | A, B, C, or D | Copy register value onto stack (register unchanged) |
| `STORE` | A, B, C, or D | Pop top into register |
| `PEEK` | — | Read top without removing |
| `ISEMPTY` | — | Set EMPTY flag (1 if stack is empty) |
| `ISFULL` | — | Set FULL flag (1 if stack is at capacity) |
| `ADD` | — | Pop two values, push `a + b` |
| `SUB` | — | Pop two values, push `a - b` (b was on top) |
| `MUL` | — | Pop two values, push `a * b` |
| `DIV` | — | Pop two values, push `a // b` (integer division) |
| `CALL` | MAIN, PLOT, IRQ, SUB | Push return marker onto stack |
| `RET` | — | Pop return marker (subroutine return) |

**Notes:**

- Comments after `;` are ignored.
- Instructions are case-insensitive (converted to uppercase).
- Arithmetic pops **b** from top, then **a**, computes **a op b**, pushes the result.
- Stack capacity is **8**; pushing when full sets ERROR (overflow).
- Popping from an empty stack sets ERROR (underflow).

---

## Example Programs

### Addition (result in register A)

```asm
PUSH 5
PUSH 2
ADD
STORE A
```

Stack: `[5]` → `[5, 2]` → `[7]` → `[]` with **A = 7**.

### Register multiply (A × B → C)

```asm
LOAD A
LOAD B
MUL
STORE C
```

Uses register values already in A and B (after reset, A=3 and B=4 by default).

### Stack checks

```asm
ISEMPTY
PUSH 1
PUSH 2
PEEK
ISFULL
```

### Call frame

```asm
CALL SUB
RET
```

---

## Architecture (Conceptual)

```
┌─────────────────────────────────────────────────────────┐
│                    Stack Runner UI                       │
├──────────────┬──────────────────────┬───────────────────┤
│  Registers   │  Instruction Console │  Flags            │
│  A B C D     │  Mini Program        │  EMPTY FULL       │
│              │  Trace / Micro-ops   │  ZERO  ERROR      │
│  Stack [8]   │  Execution Log       │  ISA Reference    │
│  SP → top    │                      │  Demos            │
└──────────────┴──────────────────────┴───────────────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │  Machine (dataclass)   │
              │  • stack (list, cap=8) │
              │  • regs {A,B,C,D}      │
              │  • flags               │
              │  • parse → execute     │
              └───────────────────────┘
```

**Core classes in `stack_simulator.py`:**

| Class | Role |
|-------|------|
| `Machine` | Stack, registers, flags, snapshot/reset |
| `ExecutionResult` | ok, message, micro_ops, before/after state |
| `StackRunnerApp` | GUI and instruction execution loop |
| `Demo` | Built-in example programs |

---

## Flags Explained

| Flag | When set to 1 |
|------|----------------|
| **EMPTY** | Stack has zero elements |
| **FULL** | Stack has reached capacity (8) |
| **ZERO** | Last arithmetic result was 0 |
| **ERROR** | Invalid instruction, overflow, underflow, or divide-by-zero |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `ModuleNotFoundError: customtkinter` | Run `pip install customtkinter` |
| Instruction rejected | Check syntax and operands (see Instruction Set) |
| Stack overflow | Stack is full; pop or reset before pushing |
| Division by zero | DIV with 0 as top operand is blocked |
| Program does nothing | Click **Load Program** before **Step** / **Run All** |

---

## Educational Use

This project is designed for courses covering:

- Stack data structure (LIFO)
- Register-based machine models
- Expression evaluation via stack (`PUSH` + `ADD`)
- Stack overflow / underflow
- Subroutine call stacks (`CALL` / `RET`)

---


