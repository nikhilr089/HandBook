# x86-64 Registers and Assembly

This guide summarizes common Microsoft x64 register roles and standard x86-64
assembly instructions using Intel syntax.

## Microsoft x64 Registers

| Register | Name / Primary Role | Calling Convention Role | Preservation Rule |
|---|---|---|---|
| `RAX` | Accumulator | Holds function return values and performs fast arithmetic | Volatile (caller-saved) |
| `RCX` | Count / 1st argument | Passes argument 1 (or the `this` pointer in object methods) | Volatile (caller-saved) |
| `RDX` | Data / 2nd argument | Passes argument 2 and stores overflow data for multiplication/division | Volatile (caller-saved) |
| `RBX` | Base | General-purpose data storage; often holds base addresses for structure access | Non-volatile (callee-saved) |
| `RSP` | Stack pointer | Points to the top of the current thread stack | Non-volatile (callee-saved) |
| `RBP` | Base frame pointer | Points to the base of the current function's stack frame | Non-volatile (callee-saved) |
| `RSI` | Source index | General-purpose data; historically used as a source pointer in memory-copy loops | Non-volatile (callee-saved) |
| `RDI` | Destination index | General-purpose data; historically used as a destination pointer in memory-copy loops | Non-volatile (callee-saved) |
| `R8` | Register 8 | Passes argument 3 | Volatile (caller-saved) |
| `R9` | Register 9 | Passes argument 4 | Volatile (caller-saved) |
| `R10` | Register 10 | Temporary scratch register; often used for static-chain pointers or syscall setup | Volatile (caller-saved) |
| `R11` | Register 11 | Temporary scratch register; heavily used by the OS and runtime for indirect calls | Volatile (caller-saved) |
| `R12` | Register 12 | General-purpose data storage across function calls | Non-volatile (callee-saved) |
| `R13` | Register 13 | General-purpose data storage across function calls | Non-volatile (callee-saved) |
| `R14` | Register 14 | General-purpose data storage across function calls | Non-volatile (callee-saved) |
| `R15` | Register 15 | General-purpose data storage across function calls | Non-volatile (callee-saved) |

> **Question 1:** Which registers must a function preserve before modifying
> them?
>
> **Question 2:** Which register receives the return value from a function?

## Assembly Instruction Syntax

Assembly instructions tell the CPU exactly what actions to perform on registers
and memory. An instruction has a mnemonic followed by operands:

```text
instruction destination, source
```

In Intel syntax, the destination operand is written first.

## 1. Data Movement Instructions

These instructions copy data between registers, memory, and immediate values
(constants).

### `mov` - Move

Copies data from the source into the destination. The source value is unchanged.

```asm
mov eax, 5       ; Write 5 into EAX
mov rbx, rax     ; Copy RAX into RBX
mov ecx, [rax]   ; Read 4 bytes from the address in RAX into ECX
```

### `lea` - Load Effective Address

Calculates a memory address expression and stores the resulting address or
number in the destination. It does not read the data at that address.

```asm
lea rax, [rbx + rsi*4 + 8]
```

This calculates `rbx + rsi*4 + 8` and stores the result in `RAX`. It is often
used for fast address and arithmetic calculations.

### `push` and `pop` - Stack Operations

- `push src` decrements `RSP` and writes `src` onto the top of the stack.
- `pop dest` reads the top of the stack into `dest` and increments `RSP`.

> **Question 3:** What is the difference between `mov rax, [rbx]` and
> `lea rax, [rbx]`?

## 2. Arithmetic Instructions

Arithmetic instructions modify flags in the `RFLAGS` register based on the
result, such as setting the Zero Flag when the result is zero.

### `add` - Addition

Calculates `dest = dest + src`.

```asm
add eax, 10
```

### `sub` - Subtraction

Calculates `dest = dest - src`.

```asm
sub esp, 32
```

Subtracting 32 from `ESP` can allocate 32 bytes of stack space.

### `inc` and `dec` - Increment and Decrement

Adds or subtracts 1 from the destination.

```asm
inc eax
dec eax
```

### `imul` - Signed Multiply

Multiplies the destination by the source and stores the signed product in the
destination.

```asm
imul eax, ebx
```

### `xor` - Exclusive OR

Performs a bitwise XOR. XORing a register with itself always produces zero.

```asm
xor eax, eax
```

This is a compact and pipeline-friendly way to zero a register.

> **Question 4:** What value does `xor eax, eax` leave in `EAX`?

## 3. Control Flow and Branching

Control-flow instructions choose the next instruction that the CPU executes.

### `cmp` - Compare

Performs `src1 - src2` internally without changing either operand. It sets
status flags such as:

- `ZF` - Zero Flag
- `CF` - Carry Flag
- `SF` - Sign Flag

```asm
cmp eax, 10
```

### `test` - Bit Test

Performs a bitwise `src1 AND src2` without saving the result and sets flags.
Testing a register against itself is commonly used to check for zero.

```asm
test eax, eax
```

### Conditional and Unconditional Jumps

These instructions change the instruction pointer (`RIP`) based on flags set by
a previous `cmp` or `test`.

| Instruction | Meaning | Condition |
|---|---|---|
| `jmp target` | Unconditional jump | Always |
| `je target` | Jump if equal | `ZF = 1` |
| `jne target` | Jump if not equal | `ZF = 0` |
| `jg target` | Jump if greater | Signed comparison |
| `jl target` | Jump if less | Signed comparison |

> **Question 5:** After `cmp eax, 10`, which jump executes when `eax == 10`?

### `call` and `ret` - Function Calls

- `call target` pushes the return address onto the stack and jumps to `target`.
- `ret` pops the return address from the stack into `RIP` and resumes the
  caller.

```asm
call function_name
ret
```

> **Question 6:** What stack operation does `call` perform before jumping to a
> function?

## Summary Cheat Sheet

| Category | Instruction | Operation | C/C++ Equivalent |
|---|---|---|---|
| Data movement | `mov a, b` | `a = b` | `a = b;` |
| Data movement | `lea a, [b+4]` | `a = address_of(b+4)` | `a = &b[1];` or `a = b + 4;` |
| Arithmetic | `add a, b` | `a = a + b` | `a += b;` |
| Arithmetic | `sub a, b` | `a = a - b` | `a -= b;` |
| Arithmetic | `xor a, a` | `a = 0` | `a = 0;` |
| Control flow | `cmp a, b` | Set flags based on `a - b` | Comparison step |
| Control flow | `je label` | Jump if equal | `if (a == b) ...` |
| Control flow | `call func` | Push return location and jump | `func();` |
| Control flow | `ret` | Pop return location and jump back | `return;` |
