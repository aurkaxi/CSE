---
aliases: [edge and level triggered modes]
---
### Edge and Level Triggered Modes

This mode is programmed using bit 3 in ICW1:
* **Edge Triggered Mode (`LTIM = 0`):** An interrupt request will be recognized by a low to high transition on an IR input. The IR input can remain high without generating another interrupt.
* **Level Triggered Mode (`LTIM = 1`):** An interrupt request will be recognized by a 'high' level on IR input, and there is no need for an edge detection. The interrupt request must be removed before the EOI command is issued or the CPU interrupts is enabled to prevent a second interrupt from occurring.

See also: [[8259 default ir7]]
