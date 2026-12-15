The assembly language details presented are not specific to just the Pentium architecture. They are applicable to the 486 and to the Pentium II and the Pentium Pro. Many details also work for the earlier Intel architectures.

### Generalities
* Many (most?) of the instructions have exactly 2 operands. If there are 2 operands, then one of them will be required to use register mode, and the other will have no restrictions on its addressing mode.
* There are most often ways of specifying the same instruction for 8-, 16-, or 32-bit operands.

### Operand Specifications
* `reg` — register mode operand, 32-bit register
* `reg8` — register mode operand, 8-bit register
* `r/m` — general addressing mode, 32-bit
* `r/m8` — general addressing mode, 8-bit
* `immed` — 32-bit immediate is in the instruction
* `immed8` — 8-bit immediate is in the instruction
* `m` — symbol (label) in the instruction is the effective address

### Data Movement
```asm
mov reg, r/m    ; copy data
    r/m, reg
    reg, immed
    r/m, immed
movsx reg, r/m8 ; sign extend and copy data
movzx reg, r/m8 ; zero extend and copy data
lea reg, m      ; get effective address
```

**Examples:**
```asm
mov EAX, 23       ; places 32-bit 2's complement immediate 23 into register EAX
movsx ECX, AL     ; sign extends the 8-bit quantity in register AL to 32 bits, and places it in ECX
mov [esp], -1     ; places value -1 into memory, address given by contents of esp
lea EBX, loop_top ; put the address assigned (by the assembler) to label loop_top into register EBX
```

### Integer Arithmetic
```asm
add reg, r/m      ; two's complement addition
    r/m, reg
    reg, immed
    r/m, immed
inc reg           ; add 1 to operand
    r/m
sub reg, r/m      ; two's complement subtraction
    r/m, reg
    reg, immed
    r/m, immed
dec reg           ; subtract 1 from operand
    r/m
neg r/m           ; get additive inverse of operand
mul eax, r/m      ; unsigned multiplication: edx||eax <- eax * r/m
imul r/m          ; 2's comp. multiplication: edx||eax <- eax * r/m
     reg, r/m     ; reg <- reg * r/m
     reg, immed   ; reg <- reg * immed
div r/m           ; unsigned division: edx||eax / r/m (eax <- quotient, edx <- remainder)
idiv r/m          ; 2's complement division: edx||eax / r/m (eax <- quotient, edx <- remainder)
cmp reg, r/m      ; sets EFLAGS based on second operand - first operand
    r/m, immed
    r/m8, immed8
    r/m, immed8   ; sign extends immed8 before subtract
```

**Examples:**
```asm
neg [eax + 4] ; takes doubleword at address eax+4 and finds its additive inverse
inc ecx       ; adds one to contents of register ecx, and result goes back to ecx
```

### Logical
```asm
not r/m       ; logical not
and reg, r/m  ; logical and (reg8, r/m8 | r/m, reg | r/m8, reg8 | r/m, immed | r/m8, immed8)
or  reg, r/m  ; logical or  (reg8, r/m8 | r/m, reg | r/m8, reg8 | r/m, immed | r/m8, immed8)
xor reg, r/m  ; logical exclusive or (reg8, r/m8 | r/m, reg | r/m8, reg8 | r/m, immed | r/m8, immed8)
test r/m, reg ; logical and to set EFLAGS (r/m8, reg8 | r/m, immed | r/m8, immed8)
```

**Examples:**
```asm
and edx, 00330000h ; logical and of contents of register edx (bitwise) with 0x00330000
```

### Floating Point Arithmetic
A set of 8 registers are organized and maintained (by hardware) as a stack of floating point values. `ST` refers to the stack top. `ST(1)` refers to the register within the stack that is next to `ST`. `ST` and `ST(0)` are synonyms. There are separate instructions to test and compare the values of floating point variables:
```asm
finit            ; initialize the FPU
fld m32/m64/ST(i); load floating point value
fldz             ; load floating point value 0.0
fst m32/m64/ST(i); store floating point value
fstp m32/m64/ST(i); store floating point value and pop ST
fadd m32/m64     ; floating point addition
fadd ST, ST(i)   ; floating point addition
fadd ST(i), ST   ; floating point addition
faddp ST(i), ST  ; floating point addition and pop ST
```

### I/O
The only instructions which actually allow the reading and writing of I/O devices are privileged. The OS must handle these things. Some simple macros are defined to do I/O:
```asm
put_ch r/m ; print character in the least significant byte of 32-bit operand
get_ch r/m ; character will be in AL
put_str m  ; print null terminated string given by label m
```

### Control Instructions
```asm
jmp m ; unconditional jump
jg  m ; jump if greater than 0
jge m ; jump if greater than or equal to 0
jl  m ; jump if less than 0
jle m ; jump if less than or equal to 0
```

---

### Navigation
* [[pentium]]
* [[pentium registers]]
* [[pentium addressing modes]]
