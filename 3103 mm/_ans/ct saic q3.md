# CT SAIC — Q3: `SUB AL, 1BH` (`AL = 9BH`)

**Question:** The register `AL` initially contains `9BH`. Derive the contents of the flags `CF`, `PF`, `ZF`, and `OF` after executing the instruction `SUB AL, 1BH`.

---

## Step 1: Convert Operands to 8-Bit Binary
* `AL = 9BH = 1001 1011` (`155` unsigned / `-101` signed)
* `1BH = 0001 1011` (`27` unsigned / `+27` signed)

---

## Step 2: Perform Subtraction (`AL - 1BH`)

### Direct Binary Subtraction
```text
  1001 1011   (9BH = 155 unsigned / -101 signed)
- 0001 1011   (1BH =  27 unsigned /  +27 signed)
-----------
  1000 0000   (80H = 128 unsigned / -128 signed)
```

### Equivalent 2's Complement Addition (for Carry/Overflow Verification)
* 2's complement of `1BH` (`0001 1011`) is `E5H` (`1110 0101`).
```text
Carry:    1  1111 1111
             1001 1011   (9BH)
           + 1110 0101   (E5H = -1BH)
           -----------
Result:   1  1000 0000   (80H)
```
* Carry into MSB: $C_6 = 1$
* Carry out of MSB: $C_7 = 1$

After execution, **`AL = 80H`** (`1000 0000`).

---

## Step 3: Derive the Requested Flags

| Flag | Value | Reason |
| :--- | :---: | :--- |
| **`CF`** (Carry Flag) | **`0`** | No borrow out of MSB ($9\text{BH} \ge 1\text{BH}$; in 2's complement addition, $\text{CF} = \overline{C_7} = \overline{1} = 0$). |
| **`PF`** (Parity Flag) | **`0`** | Result `1000 0000` has **1** `1`-bit (odd number of `1`s $\rightarrow$ odd parity). |
| **`ZF`** (Zero Flag) | **`0`** | Result is `80H` ($\neq 00\text{H}$). |
| **`OF`** (Overflow Flag) | **`0`** | $C_7 \oplus C_6 = 1 \oplus 1 = 0$. Signed check: $(-101) - (+27) = -128 = 80\text{H}$, which fits within the 8-bit signed range ($-128$ to $+127$, i.e. `-80H` to `+7FH`). |

---

### Navigation
* [[_ct saic]]
* [[8086 flag registers]]
* [[8086 flag operations]]
