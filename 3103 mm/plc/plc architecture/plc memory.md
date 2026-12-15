The memory function of the CPU stores programs and data that the CPU needs to perform various operations. The memory in PLC stores the digital control logic, the process program, and the necessary instructions to operate the system.

### Functional Organization

* **Program Memory:** Receives and holds program instructions.
* **Data Memory:** Used to temporarily hold data generated from processes or acquired through I/O devices.

The memory is organized into several sections according to the functions they perform:

* **Executive Memory:** Collection of system programs stored in ROM.
* **Scratch Pad:** Is the work area used to temporarily store the binary information used by the processor. These are volatile memory as RAM-type chips are usually used. Battery backed-up CMOS RAM are also used which may last up to 10 years.
* **Processor File:** The memory block in which programmer stores and manipulates the software. The processor file is made up of *program files*, and *data files*.
* **I/O Image Memory:** Stores the input and output image tables that the CPU works with instead of operating on the I/O directly.

---

### Memory Types

The memory used in PLC are:
* **Volatile memory:** **RAM**
* **Non-volatile memory (permanent storage):** **ROM**
  * PROM
  * EPROM
  * Electrically EPROM (EEPROM)
