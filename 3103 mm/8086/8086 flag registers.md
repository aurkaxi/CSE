The Flag register is used to hold the status flags typically after an ALU operation.
The 16-bit flag register of 8086 contains 9 active flags (six conditional & 3 control flags), other 7 flags are undefined.

|**D15​**|**D14​**|**D13​**|**D12​**|**D11​**|**D10​**|**D9​**|**D8​**|**D7​**|**D6​**|**D5​**|**D4​**|**D3​**|**D2​**|**D1​**|**D0​**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|X|X|X|X|**OF**|**DF**|**IF**|**TF**|**SF**|**ZF**|X|**AF**|X|**PF**|X|**CF**|

1. **Status flags**: It indicates certain condition that arises during the execution. They are controlled by the processor.
	1. **OF (Overflow Flag):** It will be set if the result of a signed operation is too large to fit in the number of bits available to represent it. It can be checked using the instruction `INTO` (Interrupt on Overflow)
	2. **SF (Sign Flag):** `SF = 1` if $D_{15}$ (or MSB) bit is 1 and `SF = 0` if $D_{15}$ bit is 0.
	3. **ZF (Zero Flag):** `ZF = 1` if result is zero and `ZF = 0` if the result is nonzero.
	4. **AF (Auxiliary Carry Flag):** It is set if a carry is generated out of the Lower Nibble. This is not a general-purpose flag, it is used internally by the processor to perform only 8 bit operations like  Binary to BCD conversion, DAA, and DAS.
	5. **PF (Parity Flag):** `PF = 1` for even parity of the result and `PF = 0` for odd parity of the result.
	6. **CF (Carry Flag):** This flag indicates an overflow condition for unsigned integer arithmetic. It is also used in multiple-precision arithmetic.
2. **Control flags**: It controls certain operations of the processor. They are deliberately set/ reset by the user
	1. **TF (Trap Flag):** It is used to set the Trace Mode i.e. start Single Stepping Mode. Here the μP is interrupted after every instruction so that, the program can be debugged.
	2. **IF (Interrupt Flag):** It is used to mask (disable) or unmask (enable) the INTR interrupt. It can be set by executing instruction sit and can be cleared by executing CLI instruction
	3. **DF (Direction Flag):** If this flag is set, SI and DI are in auto-decrementing mode in String Operations.

