![[80386 architecture.jpg]]

* The internal architecture of the 80386 includes six functional units that operate in parallel. The parallel operation is called as pipeline processing.
* Fetching, decoding execution, memory management, and bus access for several instructions are performed simultaneously.
* The six functional units of the 80386 are:
  1. Bus Interface Unit
  2. Code Pre-fetch Unit
  3. Instruction Decoder Unit
  4. Execution Unit
  5. Segmentation Unit
  6. Paging Unit

### Functional Units

* **Bus Interface Unit:** Connects the 80386 with memory and I/O. Based on internal requests for fetching instructions and transferring data from the code pre-fetch unit, the 80386 generates the address, data and control signals for the current bus cycles.
* **Code Pre-fetch Unit:** Pre-fetches instructions when the bus interface unit is not executing the bus cycles. It then stores them in a 16-byte instruction queue for decoding by the instruction decode unit.
* **Instruction Decoder Unit:** Translates instructions from the pre-fetch queue into micro-codes. The decoded instructions are then stored in an instruction queue (FIFO) for processing by the execution unit.
* **Execution Unit:** Processes the instructions from the instruction queue. It contains a control unit, a data unit and a protection test unit.
  * The control unit contains microcode and parallel hardware for fast multiply, divide and effective address calculation. The unit includes a 32-bit ALU, 8 general purpose registers and a 64-bit barrel shifter for performing multiple bit shifts in one clock. The data unit carries out data operations requested by the control unit.
  * The protection test unit checks for segmentation violations under the control of microcode.
* **Segmentation Unit:** Calculates and translates the logical address into linear addresses at the request of the execution unit.
* **Paging Unit:** The translated linear address is sent to the paging unit. Upon enabling the paging mechanism, the 80386 translates these linear addresses into physical addresses. If paging is not enabled, the physical address is identical to the linear address and no translation is necessary.

### Navigation
* [[80386]]
* [[80386 paging]]
