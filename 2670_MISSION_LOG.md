 ISA Design Project Mission Log

**Student Name:** Nicholas Oste
**GitHub Username:** ostensJCC
**Repository:** https://github.com/ostensJCC/ai-programming
**Semester:** Fall 2026

---

## How to Use This Log

This is a paper-and-pencil design project. You will design a small
instruction set architecture (ISA) over eight missions, each based on one
section of the Nandsmith guide:

https://nandsmith.com/learn/design-your-own-instruction-set

You do **not** need to build hardware or write a simulator. You will make
design decisions, document them, revise them when later missions force you
to, and prove the result works by hand-assembling and hand-executing a
program in your own ISA.

Complete one mission at a time, in order. Later missions depend on earlier
decisions.

**Format:** Tables, diagrams, and short prose answers. Hand-drawn diagrams
are fine if photographed or embedded clearly.

**Honesty requirement:** If a later mission forces you to change an earlier
decision, that is not a mistake, that is the project working. Document the
revision and explain what forced it.

**Reminder:** Commit and push this file to GitHub after every mission.

---

## Grading Criteria

| Criterion | Weight |
|-----------|--------|
| All eight missions complete with required tables/diagrams | 30% |
| Internal consistency (spec, opcodes, and programs agree) | 25% |
| Justified trade-offs using the guide's vocabulary | 25% |
| Hand-assembly and hand-execution correctness | 10% |
| Final reflection quality | 10% |

---

## Design Brief

Your machine is the **M-12**. Unless your instructor assigns you a
variation, it must satisfy these fixed constraints:

- Fixed **12-bit instruction word**
- Fixed **12-bit data word** (two's complement signed integers)
- Between **4 and 8 general-purpose registers**
- At least **256 words of addressable memory**
- Must be able to execute these four target programs:
  1. `max(a, b)` — larger of two values
  2. `sum_array` — sum of 8 consecutive values in memory
  3. `countdown` — a loop from 7 down to 0
  4. `abs_value` — absolute value of a signed number

These four programs are the test suite for every decision you make. If a
choice makes one of them impossible or absurd, it is the wrong choice.

---

## Resources

| Resource | Link | Used in |
|---|---|---|
| Nandsmith ISA guide | https://nandsmith.com/learn/design-your-own-instruction-set | All missions |
| Nandsmith — MARIE museum | https://nandsmith.com/computers/marie | Optional reference |
| Nandsmith — LC-3 museum | https://nandsmith.com/computers/lc-3 | Optional reference |
| Your course notes on ISA, two's complement, assembly | [link or "in class"] | Missions 01, 03, 06 |

---

## Mission 01 · The Contract

**Date completed:** 12/15/2026

### Read First

The opening section of the Nandsmith guide: "What an ISA is (and isn't)."

### Big Idea

An ISA is a promise: "if you put these bits in memory, the machine will do
this." It says nothing about how the machine is built.

### Deliverables

1. Restate the M-12 design brief in your own words. List every fixed
   constraint.

   Design a minimal functional ISA named M-12 capable of executing four specific tasks while falling in with the strict limits.
   
   Fixed 12-bit instruction word.
   Fixed 12-bit data word.
   Between 4 and 8 general-purpose registers.
   At least 256 words of addressable memory.
   Execution requirement for four target programs max(a, b), sum_array, countdown, and abs_value.

2. In one paragraph, explain the difference between an **ISA** and an
   **implementation**. Give one example of two machines with the same ISA
   but different implementations.

   An ISA is the abstract hardware/software interface the formal contract defining instruction formats, opcodes, etc. In contrast, an implementation is the physical realization of that ISA in hardware detailing pipeline stages, ALU design, clock frequency, and execution units.

   Example being: The x86-64 ISA is shared by the Intel Core i9 and AMD Ryzen 9, which have drastically different physical microarchitectures.

3. For each target program below, list what the ISA must be able to do:

| Target program | Required capabilities |
|---|---|
| max(a, b) | Comparison, conditional branching/jump, register-to-register moves or conditional moves. |
| sum_array | Base-plus-offset or indirect/pointer memory addressing, memory load, accumulator addition, pointer arithmetic, loop counter decrement, conditional branch on non-zero. |
| countdown | Immediate load, subtraction/decrement, comparison with 0, conditional branching/loop control, termination/halt. |
| abs_value | Sign test, conditional branching/jump, arithmetic negation, register copy. |

### Experiment (Constraint Change)

**What changed:** The M-12 instruction word shrinks from 12 bits to 8 bits.

**What I expected:**
I expected critical encoding bottlenecks, requiring either drastically reducing the number of registers to 2–4, limiting the addressable memory, or forcing multi-word/variable-length instructions since 8 bits cannot fit an opcode.

**What actually happened:**
Memory direct addressing became impossible in a single instruction. The target program sum_array became significantly harder because array pointer loading and indirect memory access must be split across multiple register operations. Immediate constants in countdown had to shrink to 3 bits, and branching offsets became extremely tight.

**What I changed / interpretation:**
This demonstrates why real machines choose larger word sizes: a balanced word must accommodate opcodes, multiple register specifiers, and sufficient immediate/address offsets. 8-bit instruction words force severe trade-offs like indirect-only memory access, tiny register files, and complex multi-cycle encoding.

### Comprehension Questions

1. Why does the ISA deliberately leave out how the hardware works?

   Decoupling architecture from microarchitecture permits hardware innovation, portability, and longevity. It allows the same software to run across diverse hardware implementations without requiring software rewrites.
   
2. Can two different instruction sets run on the same physical machine? Explain.

   Yes. This can be achieved via hardware microcode translation, dynamic binary translation / JIT compilation software emulation/interpreters, or multi-core architectures containing distinct execution units.
   
3. What is the most demanding capability in the four target programs, and why?
   
sum_array it simultaneously demands pointer/indirect memory addressing, array indexing/pointer incrementing, loop counter maintenance.

---

## Mission 02 · Choose Your Operand Style

**Date completed:** 12/15/2026

### Read First

Nandsmith guide, "Decision 1: how many operands?"

### Big Idea

How many things one instruction can name changes instruction count,
instruction size, and hardware complexity all at once.

### Deliverables

1. Choose one operand style for the M-12:

   - Stack (0 operands)
   - Accumulator (1 operand)
   -  [X] Two-address (2 operands)
   - Three-address load/store (3 operands)

2. Show `c = a + b` written in your chosen style.
```
   MOV r1, a; 
   ADD r1, b;
   MOV c, r1;
```
3. Write the `max(a, b)` target program as a sequence of instructions in
   your chosen style. Pseudocode is fine, but use your style faithfully.
```
   MOV r1, a;  
   MOV r2, b;  
   CMP r1, r2;  
   JGE DONE;  
   MOV r1, r2;  
   DONE:
   MOV max, r1; 
```
4. Fill in this table:

| Operand style I chose | Why |
|---|---|
| Two-address (2 operands) | A 12-bit instruction word gives just enough bits to fit a 4-bit opcode and two 3-bit register fields which directly supports the M-12 constraint of 4–8 registers. |

### Experiment (Constraint Change)

**What changed:** You must now use the **opposite** style (if you chose
two-address, use three-address; if you chose accumulator, use stack).

**What I expected:** I expected max(a, b) to use roughly the same or slightly fewer instructions because three-address operations avoid overwriting source registers, but each instruction would become much harder to pack into a 12-bit word since naming three registers consumes 9 bits before even accounting for an opcode.

**What actually happened:**
```
   LW  r1, a;
   LW  r2, b;
   SUB r3, r1, r2; 
   BLT r3, r0, B_MAX; 
   ADD r4, r1, r0; 
   J   DONE; 
   B_MAX:
   ADD r4, r2, r0; 
   DONE:
   SW  r4, max;
```
**My interpretation:**
If the instruction word were only 8 bits, Accumulator or Stack would win. In an 8-bit budget, naming two or three 3-bit registers takes 6 to 9 bits—leaving zero room for an opcode or immediate/memory address.

### Comprehension Questions

1. Why do fewer operands mean shorter instructions but more instructions
   per program?

   Each explicit operand in an instruction requires dedicated bits to specify a register or memory address; removing operands (by using an implicit accumulator or stack top) shrinks the bit width of each instruction.
   
2. Why do three-address machines usually separate `load/store` from
   arithmetic?

   Naming three operands already consumes a large portion of the instruction word. Memory addresses are much wider than register numbers, so fitting a full memory address alongside two or three registers in a fixed-length instruction is impossible.
   
3. Which operand style would make `sum_array` most painful, and why?

   Stack sum_array requires tracking two changing values at once across a loop: the running sum and the current memory pointer/index. Because a stack machine has no named registers to hold those variables side-by-side, every loop iteration requires repeatedly pushing,

---

## Mission 03 · The Encoding Budget

**Date completed:** 12/16/2026

### Read First

Nandsmith guide, "Decision 2: the encoding."

### Big Idea

The instruction word is a fixed budget. Opcode bits, register bits, and
immediate/address bits all compete for the same 12 positions.

### Deliverables

1. Draw every instruction format your ISA needs. Use a diagram like this
   and fill in real bit ranges:
```  
Format R:
11 10  9  8 | 7  6 | 5  4 | 3  2  1  0
[  opcode   |  rd  |  rs  | unused ]
 (4 bits)  (2 bits)(2 bits)  (4 bits)
Format I
11 10  9  8  | 7  6 | 5  4 | 3  2  1  0
[   opcode   |  rd  |  rs  | imm4/off4  ]
   (4 bits)  (2 bits)(2 bits)  (4 bits)
Format J
11 10  9  8 |  7  6  5  4  3  2  1  0
[   opcode   |       address8         ]
   (4 bits)          (8 bits) 
```
3. Fill in your opcode table. Add rows for every operation in your ISA:

| Mnemonic | Operation | Format | Opcode (binary) | Notes |
|---|---|---|---|---|
| NOP | No operation | R | 0000 | Pipeline stall / padding |
| MOV | rd = rs | R | 0001 | Copy register rs into rd |
| LDI | rd = sign_ext(imm4) | I | 0010 | Load 4-bit signed immediate (-8 to 7) |
| LD | rd = Mem[rs + off4] | I | 0011 | Load from memory using base register + offset |
| ST | Mem[rs + off4] = rd | I | 0100 | Store rd to memory at base register + offset |
| ADD | rd = rd + rs | R | 0101 | Add registers; updates Z and N flags |
| ADDI | rd = rd + sign_ext(imm4) | I | 0110 | Add 4-bit immediate to rd; updates flags |
| SUB | rd = rd - rs | R | 0111 | Subtract rs from rd; updates Z and N flags |
| CMP | rd - rs (flags only) | R | 1000 | Sets Z and N flags without changing rd |
| NEG | rd = 0 - rd | R | 1001 | Two's complement negation |
| JMP | PC = address8 | J | 1010 | Unconditional jump to 8-bit address |
| BLT | if (N == 1) PC = PC + off4 | I | 1011 | Branch if less than  |
| BNE | if (Z == 0) PC = PC + off4 | I | 1100 | Branch if not equal / non-zero |
| HALT | Stop execution | R | 1111 | Halts execution |

3. Answer:

a. What is the largest immediate value your format can encode?

In Format I, the 4-bit immediate field encodes 7 as a signed two's complement integer

b. How many operations could you support if you removed one register
   bit? Why did you choose the split you chose?

   Removing 1 register bit per operand frees 2 bits total in two-address formats, allowing the opcode to grow from 4 bits to 6 bits—which supports up to 2^6 = 64 operations. I chose the 4-bit opcode / 2-bit register split because 4 bits provides 16 opcodes—plenty to cover all arithmetic, memory, comparison, and branch instructions needed by the four target programs.
   
c. Did Mission 02's operand decision have to change to fit 12 bits?
   What changed and why?

   The two-address style did not have to change, as two 2-bit register fields fit comfortably inside 12 bits. However, memory-direct two-address operands had to change to register-indirect / base-plus-offset addressing.

### Experiment (Constraint Change)

**What changed:** Your register field grows from 2 bits to 3 bits.

**What I expected:**

Because each instruction names two registers, growing each register field by 1 bit consumes 2 extra bits per instruction. I expected those 2 bits to be taken directly from either the opcode or the immediate/offset field in Format

**What actually happened:**

To preserve at least 12–14 opcodes needed for the four target programs, the 4-bit opcode had to stay intact, so Format I lost 2 bits from its imm4/off4 field

11 10  9  8   7  6  5   4  3  2   1  0
[   opcode   |   rd    |   rs    |imm2 ]
   (4 bits)    (3 bits)  (3 bits) (2 bits)

**My interpretation:**
Encoding is a zero-sum trade-off because every instruction word has a fixed, rigid bit width. Every bit allocated to one capability such as naming more registers is permanently unavailable to opcodes.

### Comprehension Questions

1. Why do real ISAs use multiple instruction formats instead of one?
   
   Different instructions have completely different operand needs: an unconditional jump needs a large target address, where as an ALU instruction needs multiple register specifiers and no memory address.
   
2. What is the advantage of keeping fields in the same bit position in
every format?

   It simplifies and speeds up the hardware decoder. Because the register specifier bits are always wired to the exact same bit positions, the CPU can begin fetching values from the register file in parallel while the control unit is still decoding the opcod.

3. Why would fixed-length instructions be easier to fetch and decode than
variable-length ones?

   With fixed-length instructions, the hardware always knows the exact byte/word size of the next instruction (PC + word_size) before decoding begins, allowing it to fetch and align multiple consecutive instructions simultaneously without dependencies.

---

## Mission 04 · Registers

**Date completed:** 12/16/2026

### Read First

Nandsmith guide, "Decision 3: registers."

### Big Idea

Registers are the fastest storage and the cheapest to name but every
register bit is one less bit somewhere else.

### Deliverables

1. Fill in your register table:

| Number | Name | Purpose | Special behavior |
|---|---|---|---|
| 000 (0) | r0 / zero | Constant zero source / bit bucket | Hard-wired to 0; reads always return 0, writes are ignored |
| 001 (1) | r1 | General-purpose / primary accumulator / return value | Standard read/write 12-bit register |
| 010 (2) | r2 | General-purpose / second operand / argument | Standard read/write 12-bit register |
| 011 (3) | r3 | General-purpose / loop counter | Standard read/write 12-bit register |
| 100 (4) | r4 | General-purpose / array base pointer | Standard read/write 12-bit register |
| 101 (5) | r5 | General-purpose / temporary storage | Standard read/write 12-bit register |
| 110 (6) | r6 | General-purpose / temporary storage | Standard read/write 12-bit register |
| 111 (7) | r7 | General-purpose / temporary storage | Standard read/write 12-bit register |

2. State how many registers you chose and justify the number against the
12-bit budget.
   
   I chose 8 registers, which requires 3 bits per register specifier. In a 12-bit two-address instruction word, two 3-bit register fields consume 6 bits, leaving 4 bits for the opcode and 2 bits for small immediate/offset fields.

3. Decide: do you have a hard-wired zero register? Explain why or why not.

   Yes because Dedicating one of the 8 registers to constant zero leaves 7 writable general-purpose registers—still well above what any of the four target programs need—while saving valuable opcode space.

4. Identify every special-purpose register your machine needs (PC, flags,
stack pointer, link register, etc.) and explain what it does.

Program Counter: Holds the memory address of the next instruction to fetch. It increments automatically after each instruction fetch.

Flags/Status Register: Stores condition codes produced by arithmetic and comparison instructions. Z is set to 1 when the ALU result equals 0, and N is set to 1 when bit 11 is 1.

Instruction Register: Holds the currently fetched 12-bit instruction word while the control unit decodes the opcode and routes register operands.

### Experiment (Constraint Change)

**What changed:** Your register count drops to 4.

**What I expected:**
I expected max(a, b), countdown, and abs_value to work with little trouble since they only track 1–3 values at a time, while sum_array would feel tight—especially if one of the 4 registers was still locked as a hard-wired zero register.

**What actually happened:**
Suffered most sum_array. With only 4 registers total, keeping r0 hard-wired to zero leaves just 3 writable registers (r1, r2, r3). However, sum_array needs 4 live values simultaneously inside its loop: (1) the running sum, (2) the current array pointer/address, (3) the remaining loop count (or end address), and (4) the temporary register holding the loaded array element.

**My interpretation:**
Modern CPUs settle around 16 or 32 registers because that hits the sweet spot of diminishing returns. Fewer than 8–16 registers  causes frequent register spills to slow RAM during loops and expression evaluation, while jumping to 128 registers requires 7 bits per register specifier.

### Comprehension Questions

1. Why does "move" become "add with zero" if you have a zero register?

Because adding 0 to any number leaves its value unchanged. In an ISA with a hard-wired zero register, executing ADD rd, rs, r0 computes rs + 0 and writes the exact copy of rs into rd, eliminating the need for a separate MOV opcode in the instruction set.
   
2. Why must the program counter be accessible to the control-flow
instructions?

Control-flow instructions—such as jumps, conditional branches, and subroutine calls—work by altering the sequential order of execution. To skip over code or repeat a loop, the hardware must be able to read the current PC

3. What is the cost of saving many registers during a subroutine call?

Every live register that must be preserved across a subroutine call has to be written out to memory (pushed onto the stack) before the call and read back from memory (popped) upon return.

---

## Mission 05 · Addressing Modes

**Date completed:** 12/16/2026

### Read First

Nandsmith guide, "Decision 4: addressing modes."

### Big Idea

An instruction has to say where its data lives. The choice of addressing
modes decides whether arrays are natural or nightmarish.

### Deliverables

1. Choose one or two addressing modes for the M-12 and fill in this table:

| Mode | Syntax example | Effective address calculation | Used for |
|---|---|---|---|
| Immediate | LDI r3, 7 | None (operand value is embedded directly in the instruction) | Loading small constants/loop counts |
| Register indirect | LD r1, [r4] / ST [r4], r1 | EA = R[rs] (address held inside register rs) | Reading/writing array elements in sum_array by stepping a pointer register through memory |

2. Show how your ISA accesses element `i` of an array that starts at
address `base`. Write the relevant instructions for `sum_array`.
```
LDI  r1, 0        ; 
LDI  r4, base     ; 
LDI  r3, 8        ; 
LOOP:
LD   r2, [r4]     ; 
ADD  r1, r2       ; 
ADDI r4, 1        ; 
ADDI r3, -1       ; 
BNE  LOOP         ;
```
3. Justify why you did **not** choose the other modes from the guide.

   Direct addressing: A 256-word address space requires 8 bits for a full address, leaving too few bits inside a 12-bit instruction word alongside an opcode and register fields—and a hardcoded address cannot step across array elements in a loop.

Base + offset: Adding a dedicated offset field inside load/store instructions steals bits from register specifiers or immediate ranges within a tight 12-bit budget, and simple pointer incrementing already covers sequential array traversal.

Indexed: Requires encoding two address-contributing registers plus an opcode in 12 bits, adding hardware complexity that is unnecessary when ADD and LD [r4] can compute the address explicitly.

PC-relative: Useful for relocatable code and branches, but unnecessary as a data addressing mode for our four target programs when jumps/branches handle control flow and pointers handle data arrays.

4. State the rule: what happens if your `sum_array` program must add 8
values? Is unrolling 8 copies acceptable, or does your ISA support a
loop over memory? Explain.

ISA supports a true loop over memory using a counter (r3), a pointer register (r4), register-indirect LD, and a conditional branch (BNE). Unrolling 8 separate copies is not needed.

### Experiment (Constraint Change)

**What changed:** Your only addressing mode becomes **direct** (the
address is fixed inside the instruction).

**What I expected:**
sum_array will break because a fixed address inside each instruction cannot change dynamically as the loop steps from element 0 to element 7, and fitting an 8-bit address inside a 12-bit word leaves almost no room for opcodes and register bits.

**What actually happened:**
Writing sum_array with only direct addressing forces you to hardcode every single element address.

**My interpretation:**
Load/store ISAs avoid rich or complex addressing modes to keep instruction decoding fast, uniform, and compact—especially in narrow instruction formats. Instead of building specialized address-generation hardware for every possible mode, they provide one or two simple modes

### Comprehension Questions

1. What is the difference between immediate and direct addressing?

Immediate addressing puts the literal data value itself inside the instruction.

Direct addressing puts a memory address inside the instruction, and the CPU must read from that memory location to get the actual data value.
   
2. Why is register-indirect addressing useful for arrays?

Because the memory address lives in a register rather than being baked into the instruction, you can increment or add an offset to that register on each loop iteration to visit consecutive array elements with the exact same LD instruction.
   
3. Why is PC-relative addressing important for code that can be loaded
anywhere in memory?

PC-relative addressing specifies jump and branch targets as a signed offset from the current PC rather than a fixed absolute memory address. If the operating system or loader places the program at a different starting address in RAM, relative distances between instructions inside the program stay the same, so internal jumps and branches still land on the right instructions without rewriting addresses.

---

## Mission 06 · Control Flow

**Date completed:** 12/16/2026

### Read First

Nandsmith guide, "Decision 5: control flow."

### Big Idea

A machine that cannot decide is a calculator. Branches, loops, and calls
are what make it a computer.

### Deliverables

1. Choose your branch mechanism:

- [X] Flags set by the ALU, then branch on a flag, or
- Compare two registers inside the branch instruction, or
- Something else (describe it precisely).

2. Fill in your control-flow instruction table:

| Mnemonic | Operation | Format | Opcode | Condition |
|---|---|---|---|---|
| JMP | PC = address8 | J | 1010 | Unconditional |
| BLT | if (N == 1) PC = PC + off4 | I | 1011 | N == 1 (result/comparison < 0) |
| BNE | if (Z == 0) PC = PC + off4 | I | 1100 | Z == 0 (result/comparison != 0) |
| BEQ | if (Z == 1) PC = PC + off4 | I | 1101 | Z == 1 (result/comparison == 0) |

3. Write the `countdown` target program in your ISA. Show the loop
structure, the decrement, and the exit condition.

Assuming r3 holds the loop counter starting at 7, each pass performs the loop body, decrements r3 by 1 (which updates the Z flag via the ALU), and branches back to LOOP while r3 is not yet 0 (Z == 0):
```
LDI  r3, 7        ;
LOOP:
; --- loop body ---
ADDI r3, -1       ;
BNE  LOOP         ; 
HALT              ; 
```

4. If your ISA supports calls, describe how the return address is saved.
If it does not, explain why the target programs don't require calls.

M-12 ISA does not include a hardware call/return instruction or link register. None of the four target programs  require subroutine calls because each one is a short, self-contained task that executes in a single straight-line sequence, conditional branch, or simple loop without calling shared helper functions or recursing.

### Experiment (Constraint Change)

**What changed:** Replace your branch mechanism with the other one (flags
become register-compare, or the reverse).

**What I expected:**
Branch instructions will need to name two register operands plus a branch offset, which will squeeze the immediate/offset field inside a 12-bit instruction word and remove the need for a separate CMP instruction before branching.

**What actually happened:**
Rewriting the countdown branch using a register-compare branch instruction
```
LDI  r3, 7        ;
LOOP:
; --- loop body ---
ADDI r3, -1       ;
BNE  r3, r0, LOOP ;
HALT
```

**My interpretation:**
MIPS and RISC-V moved away from ALU condition flags because condition-code flags create an implicit hardware bottleneck/dependency across instructions, complicate out-of-order and superscalar execution.

### Comprehension Questions

1. Why does a loop require at least one backward branch?

Without a backward branch the program counter (PC) only moves forward through memory and eventually runs past the loop body without repeating it.
   
2. What is the difference between a jump and a branch?

   A jump typically changes control flow unconditionally, whereas a branch conditionally alters the PC only when a specified condition such as a flag state or register comparison—is true.
   
3. Why is a link register or return-address stack necessary for calls?

   A subroutine can be called from many different places in a program, so it cannot hardcode a single return address; saving the calling instruction's return address in a link register or on a stack lets the subroutine jump back to the exact caller once finished.

---

## Mission 07 · The Assembler

**Date completed:** 12/17/2026

### Read First

Nandsmith guide, "The assembler."

### Big Idea

Text labels and mnemonics are for humans. The assembler is the translator
that turns them into the bits your ISA promises to interpret.

### Deliverables

1. Define your assembly syntax rules:

| Element | Syntax rule | Example |
|---|---|---|
| Instructions | `MNEMONIC` followed by comma-separated operands (`rd, rs` or `rd, imm`), one instruction per line, case-insensitive | `ADD r1, r2` |
| Registers | Named `r0` through `r7` (or `zero` alias for `r0`); register-indirect memory operands enclosed in brackets `[rs]` | `LD r2, [r4]` |
| Immediates | Signed decimal integers (`-8` to `7`), hex (`0x0`–`0xF`), or binary (`0b0000`–`0b1111`); labels allowed for jump/branch targets | `ADDI r3, -1` |
| Labels | Identifier (`[A-Za-z_][A-Za-z0-9_]*`) followed by a colon `:`, either on its own line or before an instruction/directive | `LOOP:` |
| Comments | Semicolon `;` starts a comment; everything from `;` to the end of the line is ignored by the assembler | `; decrement counter` |

2. Define any data directives your assembler supports (`.word`, `.byte`,
etc.) and what they place in memory.

M-12 is a word-addressed machine with a fixed 12-bit data word, data directives place static values or reserve space directly in memory words at the current location counter

.word val1, val2, ...: Places one or more 12-bit two's complement integer values into consecutive memory words starting at the current address.

.space N: Reserves N consecutive 12-bit memory words initialized to 0.

.equ NAME, value: Defines a compile-time constant symbol without allocating a memory word

3. Describe your assembler's **two-pass** algorithm:

- Pass 1: what does it record?

Initialize the location counter LC = 0 and an empty symbol table (label -> address).
Scan the source file line by line, stripping comments and whitespace.
Whenever a label (label:) is encountered, verify it is not already defined and record symbol_table[label] = LC.
For each instruction or .word value on the line, increment LC by 1 (or by N for .space N) without emitting machine code yet.
  
- Pass 2: what does it encode, and how are labels resolved?

  Reset LC = 0 and walk the source lines a second time.

For each instruction, look up its binary opcode and format, parse its register/immediate operands, and resolve any label operand via symbol_table[label]:
Absolute jump (JMP label): Insert symbol_table[label] directly into the 8-bit address8 field.
PC-relative branch (BLT, BNE, BEQ label): Compute offset = symbol_table[label] - (LC + 1), verify it fits within the signed 4-bit offset range, and pack it into off4.
Emit the resulting 12-bit binary word and increment.

4. Write a small assembly program containing a **forward reference** (a
branch to a label defined later) and show the label resolution step.

In abs_value, the branch BGE DONE (or BLT NEG_CASE / JMP DONE) jumps forward to a label defined later in the program:
```
00: LDI  r1, -5        ; 
01: CMP  r1, r0        ; 
02: BLT  DO_NEG        ; 
03: JMP  DONE          ; 
04: DO_NEG:
05: NEG  r1            ; 
06: DONE:
07: HALT               ; 
```

### Experiment (Constraint Change)

**What changed:** Your assembler becomes **one-pass**.

**What I expected:**
Backward branches will still assemble fine because LOOP: appears earlier in the file, whereas any program with a forward branch or jump (max(a, b) and abs_value) will fail because the target label's address is unknown when the branch instruction is reached.

**What actually happened:**
max(a, b) and abs_value no longer assemble cleanly in a single pass. When the assembler reaches address 02, it has not seen DO_NEG: (04) or DONE: (06) yet, so it has no address to compute the branch offset or jump target.

**My interpretation:**
To handle forward references, a one-pass assembler must perform backpatching: it emits a placeholder value (such as 0000) in the instruction's address/offset bits, records the unresolved instruction's location in a forward-reference fixup list.

### Comprehension Questions

1. Why are two passes the classic solution for label resolution?

Programs routinely jump forward to skip if/else blocks or exit loops before the target label has been read. A first pass dedicated solely to tracking addresses guarantees every label's final location is known before a second pass tries to calculate jump addresses or relative branch offsets.
   
2. What is the difference between an instruction mnemonic and a data
directive?

An instruction mnemonic translates into an executable CPU machine instruction with an opcode that the hardware fetches and runs, whereas a data directive is a command to the assembler itself to place raw constants or reserve storage in memory without generating CPU operations.

3. What should the assembler do when it sees an opcode that is not in
your opcode table?

It should halt code generation and report a clear syntax/assembly error including the source line number and the unrecognized mnemonic, rather than silently emitting invalid bits or guessing an opcode.

---

## Mission 08 · Validation

**Date completed:** 12/17/2026
**Final checkpoint passed:** Yes

### Read First

No new reading. This mission proves the whole spec holds together.

### Big Idea

A design is only real when a program written in it can be encoded into
bits and executed by hand.

### Deliverables

1. Choose **one** target program that includes at least one branch
(`countdown` is recommended) and write it in your assembly language.
```
LDI  r3, 7        ; initialize counter r3 = 7
LOOP:
ADDI r3, -1       ; decrement r3 by 1 (updates Z flag)
BNE  LOOP         ; if Z == 0 (r3 != 0), branch back to LOOP
HALT              ; stop execution once r3 reaches 0
```
2. Hand-assemble it. Produce a table with one row per instruction:

| Address | Assembly | Machine code (binary) | Machine code (hex) |
| Address | Assembly | Machine code (binary) | Machine code (hex) |
|---|---|---|---|
| 0x00 | LDI r3, 7 | 0010 11 00 0111 | 0x2C7 |
| 0x01 | ADDI r3, -1 | 0110 11 00 1111 | 0x6CF |
| 0x02 | BNE LOOP | 1100 00 00 1110 | 0xC0E |
| 0x03 | HALT | 1111 00 00 0000 | 0xF00 |

3. Hand-execute at least **six instructions**. Show the state after each
instruction:

| Step | PC | Instruction executed | Registers changed | Memory changed | Notes |
| Step | PC | Instruction executed | Registers changed | Memory changed | Notes |
|---|---|---|---|---|---|
| 1 | 0x00 | LDI r3, 7 | r3 = 7 | None | Loads initial counter 7; PC advances to 0x01 |
| 2 | 0x01 | ADDI r3, -1 | r3 = 6 | None | r3 = 6 != 0, so Z = 0, N = 0; PC advances to 0x02 |
| 3 | 0x02 | BNE LOOP | None | None | Z == 0 is true; branch taken: PC = (0x02 + 1) + (-2) = 0x01 |
| 4 | 0x01 | ADDI r3, -1 | r3 = 5 | None | r3 = 5 != 0, so Z = 0, N = 0; PC advances to 0x02 |
| 5 | 0x02 | BNE LOOP | None | None | Z == 0 is true; branch taken: PC = 0x03 - 2 = 0x01 |
| 6 | 0x01 | ADDI r3, -1 | r3 = 4 | None | r3 = 4 != 0, so Z = 0, N = 0; PC advances to 0x02 |
| 7 | 0x02 | BNE LOOP | None | None | Z == 0 is true; branch taken: PC = 0x03 - 2 = 0x01 |

4. State the final result and confirm it matches what the program should do.

At program termination (HALT at PC = 0x03), register r3 = 0, the Zero flag Z = 1, and the loop body executed exactly 7 times

### Consistency Checklist

Before submitting, verify:

- [x] Every mnemonic in my assembled program appears in my Mission 03 opcode table
- [x] Every register I used appears in my Mission 04 register table
- [x] Every addressing mode I used appears in my Mission 05 table
- [x] Every branch condition I used appears in my Mission 06 table
- [x] My hand-assembled binary matches my Mission 03 format diagrams
- [x] The hand-execution reaches the correct answer

### Experiment (Final Constraint Change)

**What changed:** Your instructor gives you a **fifth target program**:
`count_ones(x)` — count the number of 1 bits in a 12-bit value.

**What I expected:**
To inspect individual bits of a 12-bit word efficiently, the ISA will need bitwise logical operations and bit-shift instructions.

**What actually happened:**
M-12 opcode table only has arithmetic, comparison, memory, and control flow instructions—it has no bitwise AND and no shift  instructions. While you could awkwardly simulate a left shift using ADD rd, rd (x + x = 2x) and test the top sign bit via CMP rd, r0 + BLT, doing so requires a cumbersome 12-iteration loop checking the sign bit rather than clean bitwise masking and shifting.

**My interpretation:**
Designing an ISA before knowing every future workload shows why real-world architectures—such as x86 and RISC-V leave reserved opcode encodings so new instructions can be added cleanly later without breaking backward compatibility with existing software.

### Comprehension Questions

1. Which target program came closest to being impossible in your ISA? Why?

sum_array. It simultaneously required stepping through 8 consecutive memory words without hardcoding 8 separate loads, maintaining a running sum, tracking a loop counter, and fitting everything inside a tight 12-bit instruction word where direct 8-bit memory addresses could not fit alongside opcodes and registers—making register-indirect addressing (LD r2, [r4]) and pointer incrementing (ADDI r4, 1) essential.
   
2. What is the single decision you would change if you started over?

I would include a minimal set of bitwise operations using the two reserved opcodes, or use register-compare branches if the bit budget allowed. Adding AND and SHR costs zero extra format bits while unlocking bit masking, parity checks, multiplication/division by powers of two, and tasks like count_ones(x).

3. What does "Turing complete" mean, and is the M-12 Turing complete?

A system is Turing complete if it can simulate any Turing machine—meaning it can compute any computable function given sufficient time and memory, which practically requires conditional branching/loops and the ability to read and write arbitrary memory locations. Strictly theoretically, no, because the M-12 has a finite address space rather than an infinite tape; practically, yes, because it supports conditional branching, arbitrary memory loads/stores, and arithmetic.

---

## Final Reflection

**Length:** 400–700 words total. Complete prose. No bullet points.

### Prompt 1: The Trade-Off Spiral

You made eight decisions, and later decisions kept forcing you to revisit
earlier ones. **Describe the most important revision you made and why the
constraint forced it.** What does this tell you about why real instruction
sets look the way they do?

### My Response

The most important revision is deals with direct memory addresses moving away can have the inside instructions go toward register-indirect addressing paired with multi-format instruction encoding. As for constraint forcing it at least 256 words of addressable memory requires an 8-bit address, while the M-12 instruction word is fixed at 12 bits. Trying to pack an opcode, register specifier(s), and an 8-bit direct memory address into 12 bits creates an immediate bit-budget collision—and even if it barely fit, a hardcoded address cannot step across consecutive array elements inside sum_array. Switching to register-indirect addressin lets a pointer register hold the full address and increment across iterations while keeping each 12-bit instruction compact enough for opcodes, register fields, and small immediates/offsets. And for the tells Us About Real instruction sets Real ISAs look the way they do because architecture design is a series of coupled zero-sum compromises rather than isolated choices.

### Prompt 2: From Lecture to Design

You studied ISAs in class before this project. **What did you know about
instruction sets that turned out not to matter when you had to design one?
What did you not know that turned out to matter most?**

### My Response

What turned out not to matter as much textbook details like complex CISC addressing modes, deep pipelining/out-of-order hazards, or full subroutine call/stack/link-register conventions didn't drive the M-12 design. None of the four target programs needed nested procedure calls or rich memory-addressing modes, and big-picture microarchitecture ideas stayed in the background when the main bottleneck was simply making instructions fit and run cleanly. What didn't stand out was exact bit-level accounting inside a tight 12-bit instruction word—and how every tiny choice creates a chain reaction across later decisions. Concepts like opcode width, register count, immediate size, and addressing modes often look like separate topics; when designing the M-12, widening a register field or supporting an 8-bit address space immediately squeezed immediates, offsets, or opcodes, and forced real code changes in sum_array and countdown.

### Prompt 3: The Honest Limitation

You never built this machine. You never watched its datapath move or its
decoder fire. **What could still be wrong with your ISA that paper design
cannot reveal?** What would a real construction or simulator expose?

### My Response

What could still be wrong on paper the instructions execute cleanly in isolated steps, which hides subtle edge cases, hardware timing bottlenecks, and wiring conflicts. A paper design assumes every opcode, flag update, and bit field will cooperate neatly—even when exact edge cases like two's complement overflow, PC-increment timing during branches, or sign-extension boundaries haven't been stress-tested across hundreds of inputs. For what would a real construction or simulator expose there being Control-signal and decoder bugs hidden conflicts where a single instruction accidentally activates two conflicting datapath lines. Also Timing and critical-path bottlenecks a paper spec treats every instruction as taking one step, whereas real hardware would immediately reveal whether the ALU, register file read, and immediate sign-extension can finish in one clock cycle—or whether LD/ST and BLT/BNE force a much slower clock or multi-cycle state machine. And there being more but those are just some examples.

---

## Submission Checklist

Before submitting, confirm:

- [x] All eight mission sections complete
- [x] Every mission has its required tables and diagrams
- [x] Every mission has a documented constraint-change experiment
- [x] Every mission's comprehension questions are answered in my own words
- [x] Mission 08 hand-assembly and hand-execution tables are complete
- [x] The Consistency Checklist in Mission 08 is checked
- [x] Final reflection is 400–700 words in complete prose
- [x] This file is committed and pushed to GitHub
- [x] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only read an instruction set, you read a spec. If you can
> justify why every bit is where it is, you designed one."
