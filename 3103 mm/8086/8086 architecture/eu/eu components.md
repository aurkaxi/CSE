1. **General purpose registers:** 4 general purpose 16-bit register. each register is a combination of two 8-bit register. H means higher nibble and L means lower nibble:
	1. Accumulator (`AX: AH | AL`)
	2. Base register (`BX: BH | BL`)
	3. Counter register (`CX: CH | CL`)
	4. Data register (`DX: DH | DL`)
2. **Index registers**: Both 16 bit registers are used for string related operation and for moving block of memory from one location to the other
	1. Source Index (`SI`)
	2. Destination Index (`DI`)
3. **Pointers**: 16-bit registers.
	1. Stack pointer (`SP`): It always points to the top of the stack. Used for sequential access of stack segment.
	2. Base pointer (`BP`): is used when we need to pass parameter through stack
4. **Flag register:** 16 bits. eu contains 9 active flags.
5. **Arithmetic Logic Unit**: Contains 16-bit ALU, that performs add, subtract, increment, decrement, compliment, shift binary numbers, AND, OR, XOR etc.
6. **Control unit**: directs internal operation
7. **Decoder**: Translates the instruction fetched from into series of action which EU carries out
