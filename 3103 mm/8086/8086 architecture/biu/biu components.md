1. **Segment registers:** Four 16-bit register that provides powerful memory management mechanism.:
	1. Code Segment register (`CS`)
	2. Data Segment register (`DS`)
	3. Stack Segment register (`SS`)
	4. Extra Segment register (`ES`)
2. **Instruction Pointer (`IP`):** Register that holds 16-bit address or offset of next code byte within code segment
3. **Instruction queue:** 6 bytes. it holds the instruction bytes of the next instruction to be executed by eu segment registers
4. **Address generation / Bus control circuit**: Generation of 20-bit physical address