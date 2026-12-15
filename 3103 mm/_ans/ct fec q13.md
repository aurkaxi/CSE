# CT FEC — Q13: PLC Ladder Program to Control Two Motors by X-OR Logic

**Question:** Design a Ladder Program to control (ON/OFF) two motor by X-OR logic.

---

## 1. X-OR Logic & Truth Table
An **Exclusive-OR (X-OR)** logic function produces a `TRUE` (`1`) output only when its two inputs are in **opposite states** (`0, 1` or `1, 0`), and `FALSE` (`0`) when both inputs are in the **same state** (`0, 0` or `1, 1`):

$$Y = A \oplus B = (A \cdot \overline{B}) + (\overline{A} \cdot B)$$

| Switch `A` (`X400`) | Switch `B` (`X401`) | X-OR Output ($A \oplus B$) |
| :---: | :---: | :---: |
| `0` (OFF) | `0` (OFF) | **`0` (OFF)** |
| `0` (OFF) | `1` (ON) | **`1` (ON)** |
| `1` (ON) | `0` (OFF) | **`1` (ON)** |
| `1` (ON) | `1` (ON) | **`0` (OFF)** |

---

## 2. I/O Addressing (Mitsubishi PLC Convention)

| Device | Type | Address | Function |
| :--- | :--- | :--- | :--- |
| **Switch A** | Input | `X400` | Control input 1 |
| **Switch B** | Input | `X401` | Control input 2 |
| **Motor 1 (`M1`)** | Output | `Y430` | Motor 1 contactor coil |
| **Motor 2 (`M2`)** | Output | `Y431` | Motor 2 contactor coil |

---

## 3. Ladder Program (Two Motors Controlled Together by X-OR Logic)

Both motors (`M1` and `M2`) turn **ON** when **either `X400` or `X401` (but not both)** is ON, and turn **OFF** when both switches are OFF (`0, 0`) or both are ON (`1, 1`).

### Ladder Diagram
```text
Rung 1: X-OR Control of Motor 1 (Y430) and Motor 2 (Y431)
|    X400          X401                          M1 (Y430)  |
|----] [-----------]/[-------+----------------------( )-----|
|                            |                              |
|    X400          X401      |                   M2 (Y431)  |
|----]/[-----------] [-------+----------------------( )-----|
|                                                           |
|-------------------------------------------------[ END ]---|
```

### Instruction List (Mitsubishi Format)
```text
LD X400
AND NOT X401
LD NOT X400
AND X401
ORB
OUT Y430
OUT Y431
END
```
*(Note: `ORB` ORs the two `AND` branches together.)*

---

## 4. Alternative: Mutually Exclusive Two-Motor X-OR Control (One Motor per Branch)
If the requirement is for **Motor 1 (`M1`)** to run only when `X400 = 1, X401 = 0` and **Motor 2 (`M2`)** to run only when `X400 = 0, X401 = 1` (so at most one motor runs at a time, and both stop if `X400 = X401`):

| `X400` | `X401` | `M1` (`Y430`) | `M2` (`Y431`) |
| :---: | :---: | :---: | :---: |
| `0` | `0` | `0` (OFF) | `0` (OFF) |
| `1` | `0` | **`1` (ON)** | `0` (OFF) |
| `0` | `1` | `0` (OFF) | **`1` (ON)** |
| `1` | `1` | `0` (OFF) | `0` (OFF) |

```text
Rung 1: Motor 1 (ON only when X400 = 1 and X401 = 0)
|    X400          X401                          M1 (Y430)  |
|----] [-----------]/[------------------------------( )-----|

Rung 2: Motor 2 (ON only when X400 = 0 and X401 = 1)
|    X400          X401                          M2 (Y431)  |
|----]/[-----------] [------------------------------( )-----|
|                                                           |
|-------------------------------------------------[ END ]---|
```

```text
LD X400
AND NOT X401
OUT Y430
LD NOT X400
AND X401
OUT Y431
END
```

---

### Navigation
* [[_ct fec]]
* [[plc ladder diagram]]
* [[plc ladder diagram logic gates]]
* [[plc ladder diagram symbols]]
