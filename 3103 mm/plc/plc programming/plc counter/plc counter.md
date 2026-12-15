Counters are used to detect and count piece members and events. Counter instruction is placed in a rung and will increment (or decrement) every time the rung makes a FALSE-to-TRUE transition. The count is retained until a RESET instruction is enabled. The counter has a preset value associated with it. When the count gets up to the preset value, the output goes TRUE.

EN 61131-3 differentiates **3** different counter modules:

1. **CTU:** Incremental counter
2. **CTD:** Decremental counter
3. **CTUD:** Incremental/Decremental counter

---

### Counter Instruction Parameters
![[plc counter.png]]

* **C : 1 -** counter address where *1st* address holds the status bits EN, & DN; *2nd* address holds preset value and the *3rd* address holds accumulator to hold the current value.
* **EN -** bit is TRUE as long as the counter rung is TRUE.
* **DN -** bit is TRUE when the counting is done.
* **RESET -** when this bit goes TRUE, it resets the counter.
