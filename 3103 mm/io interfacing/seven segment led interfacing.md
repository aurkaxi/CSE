---
type: note
source:
  - 6. (8255, 8259).pdf (Q7)
---

### Seven-Segment LED Overview
* Interface the 8085 Microprocessor System with seven segment display through its programmable I/O port 8255.
* Seven segment displays is often used in the digital electronic equipment to display information regarding certain process.
* I/O devices (or peripherals) such as LEDs and keyboards are essential components of the microprocessor-based or microcontroller-based systems.
* Seven-segment LEDs Often used to display BCD numbers (1 through 9) and a few alphabets.
* A group of eight LEDs physically mounted in the shape of the number eight plus a decimal point.
* Each LED is called a segment and labeled as `‘a’` through `‘g’`.

![[seven segment led.jpg]]

---

### Connecting LEDs to I/O Ports
Commonly used output peripherals in embedded systems are LEDs, seven-segment LEDs, and LCDs; the simplest is LED.

**Two ways of connecting LEDs to I/O ports:**
1. LED cathodes are grounded and logic 1 from the I/O port turns on the LEDs - The current is supplied by the I/O port called **current sourcing**.
2. LED anodes are connected to the power supply and logic 0 from the I/O port turns on the LEDs - The current is received by the chip called **current sinking**.

![[common cathode vs common anode.jpg]]

---

### Common Anode Seven-Segment LED
* In a common anode seven-segment LED, all anodes are connected together to a power supply and cathodes are connected to data lines.
* Logic 0 turns on a segment.

**Example:**
To display digit `1`, all segments except `b` and `c` should be off.

![[seven segment data lines.jpg]]

Byte `11111001` = `F9H` will display digit `1`.

![[seven segment digit 1.jpg]]
