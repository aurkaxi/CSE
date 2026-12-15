It consists of all the features that 80486 has. The additional enhancements that Pentium provides are:

1. **Wider data bus width:**
   * It has 64 bit data bus and 32 bit address bus.
   * It allows 8 byte of data info to be transferred to and from memory.
   * Bus cycle pipelining has been added to allow two bus cycles to be in progress simultaneously.

2. **Improved Cache Structure:**
   * 8KB dedicated instruction cache which gives instruction to its execution units and floating point unit via dual instruction pipeline.
   * Cache is organized in a 2 way set associative cache with 32 byte line (256 lines).
   * 8KB data cache which gives data to its execution unit.
   * This allows 32 byte transfer from cache to pre-fetch buffer which is of 64 bytes.

3. **Two parallel integer execution units:**
   * It allows the execution of two instructions to be executed simultaneously in a single processor clock.

4. **Faster floating point unit:**
   * The floating point unit has been completely redesigned over 80486.
   * Faster algorithms provide up to ten times speed-up for common operations including add, multiply etc.

5. **Branch prediction logic:**
   * The Pentium uses tech called branch prediction.
   * To implement this Pentium has two pre-fetch buffers, one to pre-fetch code in linear fashion, and one that pre-fetches code according to the Branch Target Buffer (BTB).
   * Therefore, needed code is almost pre-fetched before it is required for execution.

6. **Data Integrity and Error Detection:**
   * The Pentium has added significant data integrity and error detection capability.
   * Data parity checking is still byte-by-byte basis.
   * Address parity checking has also been added.

7. **Functional Redundancy Checking (provide maximum error detection):**
   * Two or more Pentium Processors can participate in functional redundancy checking.
   * One processor (the master) fetches the instruction and executes the instruction in normal fashion.
   * Other processor (the checker) (connected directly to the master processor's buses) verifies correctness of master processor.
   * Checker executes the instruction same as the master but doesn't drive the buses.
   * Checker samples master's output and compares the values with the internal computed values. An error signal is asserted in case mismatch occurs.

8. **Super Scalar Architecture:**
   * Processors capable of parallel instruction execution of multiple instructions are known as superscalar processors.
   * Pentium is capable in some cases of executing two integer or two floating point instructions simultaneously and thus supports superscalar architecture.

---

### Navigation
* [[pentium]]
* [[pentium architecture]]
* [[80486 features]]
