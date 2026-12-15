### Special Mask Mode (SMM)
Usually 8259 prevents interrupt requests lower or equal to the interrupt which is currently in service. If an Interrupt Request is acknowledged and an End of Interrupt command did not reset its IS bit (i.e., while executing a service routine), the 8259A would have inhibited all lower priority requests with no easy way for the routine to enable them.

In SMM 8259 permits interrupts of all levels (lower or higher) except the one currently in service. When a mask bit is set in OCW1, it inhibits further interrupts at that level and enables interrupts from all other levels (lower as well as higher) that are not masked. Thus, any interrupts may be selectively enabled by loading the mask register.

As we are specially masking the current interrupt, it is called Special Mask Mode. This mode is preferred when we don't want priority.

* **Command (OCW3):**
  * Set Special Mask Mode: `ESMM = 1, SMM = 1`
  * Clear Special Mask Mode: `ESMM = 1, SMM = 0`
