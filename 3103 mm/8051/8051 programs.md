### 1. Solve a Combinational Logic Circuit (Bit Operations)

![[8051 logic circuit program.jpg]]

Assume bit addresses: `a -> 00H`, `b -> 01H`, `c -> 02H`, `d -> 03H`, `e -> 04H`, `f -> 05H`, `g -> 06H`, `h -> 07H`, `i -> 08H`.

```asm
ORG 0
    MOV C, 00H       ; C <- a
    ANL C, 01H       ; C <- a AND b
    MOV 07H, C       ; h <- C
    MOV C, 02H       ; C <- c
    ORL C, 03H       ; C <- c OR d
    ANL C, 07H       ; C <- C AND h
    CPL C            ; C <- complement of C
    MOV 08H, C       ; i <- C
    MOV C, 04H       ; C <- e
    ORL C, /05H      ; C <- e OR (NOT) f
    ANL C, 08H       ; C <- C AND i
    MOV 06H, C       ; g <- C (final result)
HERE: SJMP HERE
END
```

---

### 2. Find Number of Positive (+ve) and Negative (-ve) Numbers in a Series

```asm
ORG 0
    MOV DPTR, #list  ; pointer
    MOV R7, #0AH     ; loop count (10 numbers)
    MOV R6, #00H     ; positive count
    MOV R5, #00H     ; -ve count
back:
    CLR A            ; index
    MOVC A, @A+DPTR  ; get number from list
    RLC A            ; rotate left to check MSB
    JC negative
positive:
    INC R6           ; increment positive count
    SJMP next
negative:
    INC R5           ; increment negative count
next:
    INC DPTR         ; point to next number in list
    DJNZ R7, back    ; loop 10 times
    MOV 20H, R6      ; store positive count
    MOV 21H, R5      ; store negative count
here: SJMP here
list: DB 79H, -11H, 34H, -25H, 69H, 75H, -03H, 17H, 16H, 00H
END
```

---

### 3. Find Numbers Divisible by 5 in a Series

```asm
ORG 0
    MOV DPTR, #list  ; pointer
    MOV R7, #0AH     ; loop count
    MOV R6, #00H     ; result
back:
    CLR A            ; index
    MOVC A, @A+DPTR  ; get number from list
    MOV B, #5        ; divisor
    DIV AB           ; divide by 5
    MOV A, B         ; A gets remainder
    JNZ skip         ; if not zero, then skip
    INC R6           ; increment result
skip:
    INC DPTR         ; point to next number in list
    DJNZ R7, back    ; loop 10 times
    MOV 20H, R6      ; store result
here: SJMP here
list: DB 0, 5, 10, 11, 12, 13, 15, 20, 21, 22
END
```

---

### 4. 8-Bit Multiplication & 8-Bit Division

#### 8-Bit Multiplication (`[20H] * [21H]` $\rightarrow$ `22H` (LB), `23H` (HB))
```asm
ORG 0
start:
    MOV A, 20H       ; take first number in A
    MOV B, 21H       ; take second number in B
    MUL AB           ; Multiply the numbers
    MOV 22H, A       ; store lower byte of result (A) at 22H
    MOV 23H, B       ; store higher byte of result (B) at 23H
here: SJMP here
END
```

#### 8-Bit Division (`[20H] / [21H]` $\rightarrow$ `22H` (Quotient), `23H` (Remainder))
```asm
ORG 0
start:
    MOV A, 20H       ; take dividend in A
    MOV B, 21H       ; take divisor in B
    DIV AB           ; divide the numbers
    MOV 22H, A       ; store quotient (A) at 22H
    MOV 23H, B       ; store remainder (B) at 23H
here: SJMP here
END
```

---

### 5. Shift 4 Bytes in Internal RAM (`20H–23H`: `a, b, c, d` $\rightarrow$ `b, c, d, a` using `XCH`)

```asm
    MOV R7, #03H     ; loop count
    MOV R0, #20H     ; pointer
    MOV R1, #21H     ; pointer
BACK:
    MOV A, @R0       ; get 1st
    XCH A, @R1       ; xch with 2nd
    MOV @R0, A       ; store back at 1st
    INC R0           ; next address
    INC R1           ; next address
    DJNZ R7, BACK    ; loop 3 times
HERE:
    SJMP HERE        ; done
```

---

### 6. Hex to BCD Conversion (e.g., `81H` $\rightarrow$ `129D`)

Divide by `100D` to get the 100s digit in `A` and remainder in `B`, then divide the remainder by `10D` to get 10s (`A`) and 1s (`B`), `SWAP A`, and `ADD A, B`:

```asm
    MOV A, 40H       ; Hex number at 40H
    MOV B, #100      ; Divide by 100d
    DIV AB           ; A = 100s digit, B = remainder
    MOV 41H, A       ; Store 100s digit
    MOV A, B
    MOV B, #10       ; Divide remainder by 10d
    DIV AB           ; A = 10s digit, B = 1s digit
    SWAP A           ; Move 10s digit to upper nibble
    ADD A, B         ; Combine 10s and 1s digits
    MOV 42H, A       ; Store packed BCD at 42H
```
