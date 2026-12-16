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
| Immediate | LDI r3, 7 | None (operand value is embedded directly in the instruction) | Loading small constants/loop counts (such as 7 in countdown or 0 to initialize an accumulator) |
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

**Date completed:** [Date]

### Read First

Nandsmith guide, "Decision 5: control flow."

### Big Idea

A machine that cannot decide is a calculator. Branches, loops, and calls
are what make it a computer.

### Deliverables

1. Choose your branch mechanism:

- Flags set by the ALU, then branch on a flag, or
- Compare two registers inside the branch instruction, or
- Something else (describe it precisely).

2. Fill in your control-flow instruction table:

| Mnemonic | Operation | Format | Opcode | Condition |
|---|---|---|---|---|
| | | | | |

3. Write the `countdown` target program in your ISA. Show the loop
structure, the decrement, and the exit condition.

4. If your ISA supports calls, describe how the return address is saved.
If it does not, explain why the target programs don't require calls.

### Experiment (Constraint Change)

**What changed:** Replace your branch mechanism with the other one (flags
become register-compare, or the reverse).

**What I expected:**
[What did you think would get better or worse?]

**What actually happened:**
[Rewrite one branch from `countdown` in the new mechanism.]

**My interpretation:**
[Why did MIPS/RISC-V move away from ALU flags?]

### Comprehension Questions

1. Why does a loop require at least one backward branch?
2. What is the difference between a jump and a branch?
3. Why is a link register or return-address stack necessary for calls?

---

## Mission 07 · The Assembler

**Date completed:** [Date]

### Read First

Nandsmith guide, "The assembler."

### Big Idea

Text labels and mnemonics are for humans. The assembler is the translator
that turns them into the bits your ISA promises to interpret.

### Deliverables

1. Define your assembly syntax rules:

| Element | Syntax rule | Example |
|---|---|---|
| Instructions | | |
| Registers | | |
| Immediates | | |
| Labels | | |
| Comments | | |

2. Define any data directives your assembler supports (`.word`, `.byte`,
etc.) and what they place in memory.

3. Describe your assembler's **two-pass** algorithm:

- Pass 1: what does it record?
- Pass 2: what does it encode, and how are labels resolved?

4. Write a small assembly program containing a **forward reference** (a
branch to a label defined later) and show the label resolution step.

### Experiment (Constraint Change)

**What changed:** Your assembler becomes **one-pass**.

**What I expected:**
[What did you think would break?]

**What actually happened:**
[Which of your example programs no longer assembles, and why?]

**My interpretation:**
[What would a one-pass assembler have to do to handle forward references?]

### Comprehension Questions

1. Why are two passes the classic solution for label resolution?
2. What is the difference between an instruction mnemonic and a data
directive?
3. What should the assembler do when it sees an opcode that is not in
your opcode table?

---

## Mission 08 · Validation

**Date completed:** [Date]
**Final checkpoint passed:** [Yes / No]

### Read First

No new reading. This mission proves the whole spec holds together.

### Big Idea

A design is only real when a program written in it can be encoded into
bits and executed by hand.

### Deliverables

1. Choose **one** target program that includes at least one branch
(`countdown` is recommended) and write it in your assembly language.

2. Hand-assemble it. Produce a table with one row per instruction:

| Address | Assembly | Machine code (binary) | Machine code (hex) |
|---|---|---|---|
| | | | |

3. Hand-execute at least **six instructions**. Show the state after each
instruction:

| Step | PC | Instruction executed | Registers changed | Memory changed | Notes |
|---|---|---|---|---|---|
| | | | | | |

4. State the final result and confirm it matches what the program should
do.

### Consistency Checklist

Before submitting, verify:

- [ ] Every mnemonic in my assembled program appears in my Mission 03 opcode table
- [ ] Every register I used appears in my Mission 04 register table
- [ ] Every addressing mode I used appears in my Mission 05 table
- [ ] Every branch condition I used appears in my Mission 06 table
- [ ] My hand-assembled binary matches my Mission 03 format diagrams
- [ ] The hand-execution reaches the correct answer

### Experiment (Final Constraint Change)

**What changed:** Your instructor gives you a **fifth target program**:
`count_ones(x)` — count the number of 1 bits in a 12-bit value.

**What I expected:**
[What did you think your ISA would need?]

**What actually happened:**
[Write `count_ones` in your ISA, or identify the missing capability.]

**My interpretation:**
[What did designing an ISA *before* knowing every program teach you about
real-world instruction sets that grow extensions over time?]

### Comprehension Questions

1. Which target program came closest to being impossible in your ISA? Why?
2. What is the single decision you would change if you started over?
3. What does "Turing complete" mean, and is the M-12 Turing complete?

---

## Final Reflection

**Length:** 400–700 words total. Complete prose. No bullet points.

### Prompt 1: The Trade-Off Spiral

You made eight decisions, and later decisions kept forcing you to revisit
earlier ones. **Describe the most important revision you made and why the
constraint forced it.** What does this tell you about why real instruction
sets look the way they do?

### My Response

[Write here]

### Prompt 2: From Lecture to Design

You studied ISAs in class before this project. **What did you know about
instruction sets that turned out not to matter when you had to design one?
What did you not know that turned out to matter most?**

### My Response

[Write here]

### Prompt 3: The Honest Limitation

You never built this machine. You never watched its datapath move or its
decoder fire. **What could still be wrong with your ISA that paper design
cannot reveal?** What would a real construction or simulator expose?

### My Response

[Write here]

---

## Submission Checklist

Before submitting, confirm:

- [ ] All eight mission sections complete
- [ ] Every mission has its required tables and diagrams
- [ ] Every mission has a documented constraint-change experiment
- [ ] Every mission's comprehension questions are answered in my own words
- [ ] Mission 08 hand-assembly and hand-execution tables are complete
- [ ] The Consistency Checklist in Mission 08 is checked
- [ ] Final reflection is 400–700 words in complete prose
- [ ] This file is committed and pushed to GitHub
- [ ] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only read an instruction set, you read a spec. If you can
> justify why every bit is where it is, you designed one."
