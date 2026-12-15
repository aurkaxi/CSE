### Fully Nested Mode (FNM)
It is the default mode of 8259. It is entered after initialization unless another mode is programmed. It is a fixed priority mode: IR0 has the highest priority and IR7 has the lowest priority. It is preferred for "Single" 8259.

When an interrupt is acknowledged the highest priority request is determined and its vector placed on the bus. Additionally, a bit of the Interrupt Service register (IS0–IS7) is set. This bit remains set until the microprocessor issues an End of Interrupt (EOI) command immediately before returning from the service routine, or if AEOI (Automatic End of Interrupt) bit is set, until the trailing edge of the last $\overline{\text{INTA}}$.

While the IS bit is set, all further interrupts of the same or lower priority are inhibited, while higher levels will generate an interrupt (which will be acknowledged only if the microprocessor internal Interrupt enable flip-flop has been re-enabled through software).

---

### Special Fully Nested Mode (SFNM)
This mode can be used for the Master 8259 in a cascaded configuration, where cascading is used and the priority has to be conserved within each slave. In this case the fully nested mode will be programmed to the master (using ICW4). Its priority structure is fixed and is the same as FNM (IR0 highest and IR7 lowest).

This mode is similar to the normal nested mode with the following exceptions:
1. When an interrupt request from a certain slave is in service this slave is not locked out from the master's priority logic and further interrupt requests from higher priority IR's within the slave will be recognized by the master and will initiate interrupts to the processor. (In the normal nested mode a slave is masked out when its request is in service and no higher requests from the same slave can be serviced.)
2. When exiting the Interrupt Service routine the software has to check whether the interrupt serviced was the only one from that slave. This is done by sending a non-specific End of Interrupt (EOI) command to the slave and then reading its In-Service register and checking for zero. If it is empty, a non-specific EOI can be sent to the master too. If not, no EOI should be sent.
