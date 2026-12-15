### Logical Function: AND
![[plc ladder and.png]]

| IN 1 | IN 2 | OUT |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

```text
LD IN 1
AND IN 2
= OUT
END
```

---

### Logical Function: OR
![[plc ladder or.png]]

| IN 1 | IN 2 | OUT |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

```text
LD IN 1
OR IN 2
= OUT
END
```

---

### Logical Function: NAND
![[plc ladder nand.png]]

| IN 1 | IN 2 | OUT |
| :---: | :---: | :---: |
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

```text
LD NOT IN 1
OR NOT IN 2
= OUT
END
```

---

### Logical Function: NOR
![[plc ladder nor.png]]

| IN 1 | IN 2 | OUT |
| :---: | :---: | :---: |
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

```text
LD NOT IN 1
AND NOT IN 2
= OUT
END
```

---

### Logical Function: XOR (Mitsubishi Example)
![[plc ladder xor.png]]

| IN 1 | IN 2 | OUT |
| :---: | :---: | :---: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

```text
LD X400
AND NOT X401
LD NOT X400
AND X401
ORB
OUT Y430
END
```

*ORB: OR branches/block together.*
