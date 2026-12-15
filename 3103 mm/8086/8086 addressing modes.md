the 8086 has 12 basic addressing modes classified into five groups
# Addressing Modes for Accessing Data in Memory (6 Modes)
## 1. Direct Addressing Mode
In this mode, the offset address of the operand is directly specified in the instruction, with the segment indicated by the instruction.
> [!example] `MOV CL, [4321H]`
Moves data from location 4321H in the Data Segment into CL
Physical Address (PA) = DS * 10H + 4321H
Assume DS = 5000H -> PA = 50000H + 4321H = 54321H
CL <- [54321H]

> [!example] `MOV CX, [4320H]` Moves data from locations 4320H and 4321H in DS into CL and CH respectively
## 2. Register Indirect Addressing Mode
The microprocessor uses one of the two base registers (`BP`, `BX`) or two index registers (`SI`, `DI`) to provide the offset address for the data byte. 
The default segment is indicated by the base register:
- `BX` -> Data Segment
- `BP` -> Stack Segment

> [!example] `MOV CL, [BX]`
> Moves a byte from the address pointed by BX in Data Segment into CL
> PA = DS * 10H + BX

> [!example] `MOV [BP], CL `
> Moves a byte from CL into the location pointed by BP in Stack Segment
> PA = SS * 10H + BP

## 3. Based Addressing Mode
In this mode, the effective address is calculated using one of the two base registers (`BX` or `BP`) plus an 8-bit or 16-bit displacement. 
The segment is indicated by the Base Register 
- `BX` -> Data Segment
- `BP` -> Stack Segment

> [!example] `MOV CL, [BX+4] `
> Moves a byte from address (BX + 4H) in Data Segment to CL
> PA = DS * 10H + BX + 4H

> [!example] `MOV 12H[BP], CL`
> Moves a byte from CL to location (BP + 12H) in Stack Segment
> PA = SS * 10H + BP + 12H
## 4. Indexed Addressing Mode
In this mode, the effective address is calculated using one of the two index registers (`SI` or `DI`) plus an 8-bit or 16-bit displacement. By default, it operates on the Data Segment (`DS`).

> [!example] `MOV CL, [SI+4]`
> Moves a byte from the address pointed by SI+4 in Data Segment into CL.
> Physical Address: DS * 10H + SI + 4H

> [!example] `MOV 12H[DI], CL`
> Moves a byte from CL to location pointed by DI+12H in the Data Segment.
> Physical Address: DS * 10H + DI + 12H
## 5. Based Indexed Addressing Mode
The operand address is calculated as a **Base register + Index register**.

> [!example] `MOV CL, [BX+SI]`
Moves a byte from address (BX + SI) in Data Segment to CL
PA = DS * 10H + BX + SI

> [!example] `MOV [BP+DI], CL`
Moves a byte from CL into address (BP + DI) in Stack Segment
PA = SS * 10H + BP + DI
## 6. Based Indexed with Displacement Addressing Mode
The operand address is calculated as **Base register + Index register + 8-bit or 16-bit displacement**.

> [!example] `MOV CL, [BX+DI+20]`
> Moves a byte from Data Segment (uses DS)
> PA = DS * 10H + BX + DI + 20H

> [!example] `MOV [BP+SI+2000], CL`
Moves a byte from CL into Stack Segment (uses SS)
PA = SS * 10H + BP + SI + 2000H
# Addressing Modes for Accessing Immediate & Register Data (2 Modes)
## 7. Immediate Addressing Mode
In this mode, the operand is specified directly in the instruction itself. Instructions are longer, but the operands are easily identified.

> [!example] `MOV CL, 12H` Moves 12H immediately into CL register

> [!example] `MOV BX, 1234H` Moves 1234H immediately into BX register
## 8. Register Addressing Mode
In this mode, operands are specified using registers. Instructions are shorter, though operands cannot be identified simply by looking at the instruction.

> [!example] `MOV CL, DL` Moves data of DL register into CL register

> [!example] `MOV AX, BX` Moves data of BX register into AX register
# Addressing Modes for Accessing I/O Ports (2 Modes)
## 9. Fixed (Direct) Port Addressing Mode
In this mode, an 8-bit I/O port address is directly specified as part of the instruction. It can access up to $2^8 = 256$ I/O ports (`00H` to `FFH`).

> [!example] `IN AL, 80H` Moves a byte from input port 80H into AL register.

> [!example] `OUT 82H, AL` Moves a byte from AL register to output port 82H. 
## 10. Variable (Indirect) Port Addressing Mode
In this mode, the 16-bit I/O port address is held in the `DX` register. It can access up to $2^{16} = 65,536$ I/O ports (`0000H` to `FFFFH`).

> [!example] `MOV DX, 03F8H` Loads 16-bit port address 03F8H into DX.

> [!example] `IN AL, DX` Moves a byte from the port pointed by DX into AL.

> [!example] `OUT DX, AX` Moves a word from AX into ports pointed by DX and DX+1.
# 11. Relative Addressing Mode
In this mode, the target address of a branch or jump instruction is specified as an 8-bit or 16-bit signed displacement relative to the current contents of the Instruction Pointer (`IP`) within the Code Segment (`CS`).

> [!example] `JMP SHORT NEXT`
> Adds signed 8-bit displacement to IP to jump to label NEXT.
> Physical Address: CS * 10H + (IP + 8-bit signed displacement)

> [!example] `JE 20H`
> If ZF = 1, adds 20H to IP and transfers control.
> Physical Address: CS * 10H + (IP + 20H)
# 12. Implied (Implicit) Addressing Mode
In this mode, the operands are implied by the instruction itself and are not explicitly specified.

> [!example] `STC` Sets the Carry Flag (CF = 1)

> [!example] `CLD` Clears the Direction Flag (DF = 0)

# Important Points for Addressing Modes
1. Anything enclosed in square brackets `[...]` represents an **Offset Address** (also called **Effective Address**).
2. The `MOV` instruction operates on the **Data Segment (`DS`)** by default unless specified otherwise.
3. `BX` and `BP` are **Base Registers**:
    - `BX` holds the offset address for the **Data Segment (`DS`)**.
    - `BP` holds the offset address for the **Stack Segment (`SS`)**.
4. `SI` and `DI` are **Index Registers**.
5. The active segment is determined by the **Base Register**, not by the Index Register.

Example: `MOV AL, [M]` — Here `M` is effective address or offset address. 
$$\text{20-bit memory address} = \text{Contents of Data Segment} \times 10\text{H} + \text{Effective address}$$

- For Source Index `[SI]`: $\text{20-bit address} = [DS] \times 10\text{H} + [SI]$
- For Destination Index `[DI]` (in string instructions): $\text{20-bit address} = [ES] \times 10\text{H} + [DI]$
- For Destination Index `[DI]` (in general data instructions like `MOV`): $\text{20-bit address} = [DS] \times 10\text{H} + [DI]$