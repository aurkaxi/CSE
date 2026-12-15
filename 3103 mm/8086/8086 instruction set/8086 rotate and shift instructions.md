# 8086 Rotate and Shift Instructions

## Shift Instructions

### 1. `SAL` / `SHL destination, count`
* **LEFT-Shifts** the bits of `destination`.
* **MSB** shifted into the **CARRY (`CF`)**.
* **LSB** gets a **`0`**.
* Bits are shifted `count` number of times:
  * If `count = 1`, it is directly specified in the instruction.
  * If `count > 1`, it has to be given using the `CL` register.
* **Destination:** Register, Memory Location.

> [!example]
> ```asm
> SAL BL, 1      ; Left-Shift BL bits, once.
> ```
> * Assume before operation: `BL = 0011 0011` and `CF = 1`
>   * `Carry | Destination` → `1 | 00110011`
> * After operation: `BL = 0110 0110` and `CF = 0`
>   * `0 | 01100110`
>
> ```asm
> MOV CL, 05H    ; Load number of shifts in CL register.
> SAL BL, CL     ; Left-Shift BL bits CL (5) number of times.
> ```

---

### 2. `SHR destination, count`
* **RIGHT-Shifts** the bits of `destination`.
* **MSB** gets a **`0`** (∴ Sign is lost).
* **LSB** shifted into the **CARRY (`CF`)**.
* Bits are shifted `count` number of times:
  * If `count = 1`, it is directly specified in the instruction.
  * If `count > 1`, it has to be given using the `CL` register.

> [!example]
> ```asm
> SHR BL, 1      ; Right-Shift BL bits, once.
> ```
> * Assume before operation: `BL = 0011 0011` and `CF = 0`
>   * `0 | 00110011 | 0`
> * After operation: `BL = 0001 1001` and `CF = 1`
>   * `00011001 | 1`

---

### 3. `SAR destination, count`
* **RIGHT-Shifts** the bits of `destination`.
* **MSB** placed in **MSB itself** (∴ Sign is preserved).
* **LSB** shifted into the **CARRY (`CF`)**.
* Bits are shifted `count` number of times:
  * If `count = 1`, it is directly specified in the instruction.
  * If `count > 1`, it has to be given using the `CL` register.
* **Destination:** Register, Memory Location.

> [!example]
> ```asm
> SAR BL, 1      ; Right-Shift BL bits, once.
> ```
> * Assume before operation: `BL = 0011 0011` and `CF = 0`
>   * `00110011 | 0`
> * After operation: `BL = 0001 1001` and `CF = 1`
>   * `00011001 | 1`

---

## Rotate Instructions

### 1. `ROL destination, count`
![[8086 rol.png]]
* **LEFT-Shifts** the bits of `destination`.
* **MSB** shifted into the **CARRY (`CF`)**.
* **MSB** also goes to **LSB**.
* Bits are shifted `count` number of times:
  * If `count = 1`, it is directly specified in the instruction.
  * If `count > 1`, it has to be loaded in the `CL` register, and `CL` gives the count in the instruction.
* **Destination:** Register, Memory Location.

> [!example]
> ```asm
> ROL BL, 1      ; Left-Shift BL bits once.
> MOV CL, 05H    ; Load number of shifts in CL register.
> ROL BL, CL     ; Left-Shift BL bits CL (5) number of times.
> ```

---

### 2. `ROR destination, count`
![[8086 ror.png]]
* **RIGHT-Shifts** the bits of `destination`.
* **LSB** shifted into the **CARRY (`CF`)**.
* **LSB** also goes to **MSB**.
* Bits are shifted `count` number of times:
  * If `count = 1`, it is directly specified in the instruction.
  * If `count > 1`, it has to be loaded in the `CL` register, and `CL` gives the count in the instruction.

> [!example]
> ```asm
> ROR BL, 1      ; Right-Shift BL bits once.
> ```

---

### 3. `RCL destination, count`
![[8086 rcl.png]]
* **LEFT-Shifts** the bits of `destination`.
* **MSB** shifted into the Carry Flag (**`CF`**).
* **`CF`** goes to **LSB**.
* Bits are shifted `count` number of times:
  * If `count = 1`, it is directly specified in the instruction.
  * If `count > 1`, it has to be loaded in the `CL` register, and `CL` is specified as the count in the instruction.
* **Destination:** Register, Memory Location.

> [!example]
> ```asm
> RCL BL, 1      ; Left-Shift BL bits once.
> ```

---

### 4. `RCR destination, count`
![[8086 rcr.png]]
* **RIGHT-Shifts** the bits of `destination`.
* **LSB** shifted into the **`CF`**.
* **`CF`** goes to **MSB**.
* Bits are shifted `count` number of times:
  * If `count = 1`, it is directly specified in the instruction.
  * If `count > 1`, it has to be loaded in the `CL` register, and `CL` is specified as the count in the instruction.
* **Destination:** Register, Memory Location.

> [!example]
> ```asm
> RCR BL, 1      ; Right-Shift BL bits once.
> MOV CL, 05H    ; Load number of shifts in CL register.
> RCR BL, CL     ; Right-Shift BL bits CL (5) number of times.
> ```

---

### Navigation
* [[8086 instruction set]]
* [[8086 logical instructions]]
* [[8086 arithmatic instructions]]
