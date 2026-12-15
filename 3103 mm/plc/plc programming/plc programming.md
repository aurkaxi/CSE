EN 61131-3 defines **five** PLC programming languages:

1. **Ladder Diagram (LD):** Graphic language derived from circuit diagram of directly wired relay controls.
![[plc ld example.jpg]]
2. **Function Block Diagram (FBD):** Functions & function blocks are represented graphically and interconnected into networks.
![[plc fbd example.jpg]]
3. **Instruction List (IL):** Textual assembler-type language consisting of an operator and an operand.
```text
LD Part-TypeA
OR Part-TypeB
AND Part-present
AND Drill-ok
ST Sleeve-in
```
4. **Structured Text (ST):** High level language based on Pascal.
```pascal
Sleeve-in := (Part-TypeA OR Part-TypeB) AND Part-present AND Drill-ok;
```
5. **Sequential Function Chart (SFC):** A language resource for the structuring of sequence-oriented control programs.

---

### Instruction List (IL) Mnemonics

| IEC1131 | Mitsubishi | OMRON | AB¹ | CH² | Siemens |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LD | LD | LD | X10 | STR/AND | A |
| LDN | LDI | LD NOT | XIC | STN/ANN | AN |
| ST | OUT | OUT | OTE | OUT | = |
| AND | AND | AND | AND | | A |
| O | OR | OR | OR | | O |

¹Allen-Bradley
²Cutler-Hammer

*IL codes used differ to some extent from manufacturer to manufacturer, and IEC 1131-3 is the proposed standard to unify IL codes.*

---

### Navigation
* [[plc ladder diagram]]
* [[plc data handling]]
* [[plc timer]]
* [[plc counter]]
