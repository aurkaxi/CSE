### General Addressing Mode

Intel Pentium architectures support a general addressing mode formula:

$$\text{Effective Address} = \text{Base Reg} + (\text{Index Reg} \times \text{Scaling Factor}) + \text{Displacement}$$

* **Base Reg:** `EAX`, `EBX`, `ECX`, `EDX`, `ESP`, or `EBP`
* **Index Reg:** `EDI` or `ESI`
* **Scaling Factor:** `1`, `2`, `4`, or `8`

> [!example] `[EAX][EDI*2 + 80]`
> Syntax varies by assembler/preprocessor. Here, the effective address is calculated as:
> `(EDI × 2) + 80 + EAX`

High-level language compilers rarely use the full complex form; simplified versions are much more common.

---

### Simplified Addressing Modes

#### 1. Register Mode
The operand is in a register (the effective address is the register itself).

```asm
mov eax, ecx      ; Copies contents of ECX into EAX (both operands use register mode)
```

#### 2. Immediate Mode
The operand is embedded directly within the instruction.

```asm
mov eax, 26       ; Second operand is immediate; copies 26 into EAX
```

#### 3. Register Direct Mode
The effective address is held in a register.

```asm
mov eax, [esp]    ; Copies memory contents at address pointed to by ESP into EAX
```

#### 4. Direct Mode
The effective address is specified directly in the instruction.

```asm
mov eax, var_name ; Copies memory contents at address var_name into EAX
```

#### 5. Base Displacement Mode
The effective address is the sum of a constant (displacement) and the contents of a register.

```asm
mov eax, [esp + 4] ; Adds 4 to ESP to form effective address, copies memory contents into EAX
```

#### 6. Base-Indexed Mode
The effective address is the sum of the contents of two registers. *(There are restrictions on the combinations of registers that can be used.)*

```asm
mov eax, [esp][esi] ; Adds ESP and ESI to form effective address, copies memory contents into EAX
```

#### 7. PC Relative Mode
The effective address is the sum of the contents of the Program Counter (PC) and an offset constant contained within the machine code instruction, with the resulting sum placed back into the PC. *(The assembler generates the offset automatically from the label.)*

```asm
jmp a_label       ; Jumps to PC + assembler-generated offset
```
