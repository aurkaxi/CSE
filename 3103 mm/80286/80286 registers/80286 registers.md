# 80286 Registers

![[80286 register set.jpg]]

The **80286** register organization consists of:

1. **Eight 16-bit General-Purpose Registers:** `AX`, `BX`, `CX`, `DX`, `SP`, `BP`, `SI`, `DI` (with `AX`–`DX` byte-addressable as `AH/AL`, `BH/BL`, `CH/CL`, `DH/DL`).
2. **Four 16-bit Segment Registers:** `CS` (Code Segment), `DS` (Data Segment), `SS` (Stack Segment), `ES` (Extra Segment).
3. **16-bit Instruction Pointer (`IP`).**
4. **Flag Register** (contains 8086 status/control flags plus `IOPL` and `NT` system flags).
5. **16-bit Machine Status Word (`MSW`) Register** (new in 80286).

---

### Navigation
* [[80286]]
* [[80286 flag register]]
* [[80286 msw]]
