**Processor** is a microprocessor-based CPU and is the part of PLC that is capable of reading and executing program instructions and data.

* CPU executes a program stored in the executive memory which is set by the manufacturer.
* It consists of a microprocessor which interprets the input signal and carries out the control actions according to the program stored in the memory, communicating the decision as an action signal to the output.
* It organizes all control activity by receiving inputs, performing logical decisions according to the program, and controlling the outputs.
* CPU does not operate on the I/O directly. Rather, it works with the I/O image stored in the I/O image memory. The I/O interface is responsible for transferring the image outputs to the I/O system, reading the inputs from the I/O system, and writing them into I/O image memory.

---

### Scanning Operation & Scan Time

If the self-diagnostic check determines that the system is operating properly, PLC starts scanning operation:

1. **Update the Input Image Table**
2. **Scan Program Instructions**
3. **Update Output Terminals**

* It scans the total information package stored in the memory and input and output devices continuously.
* During the scan, the CPU executes instructions based on input data, sends appropriate output responses to the output devices, updates data acquisition systems, and indicates condition changes.
* Three-step scanning process is continuous and is repeated many times each second.
* The time it takes to complete one scan depends on the size of the program/memory, the configuration of the system, and the microprocessor clock speed.

---

### Watchdog Timer

* A **‘watchdog’ timer** is provided to time the CPU to execute the user’s program.
* If this time exceeds a predetermined value, watchdog timer will indicate fault and execute subsequent predefined procedure.
