I/O system acts as the eyes, ears and hands of PLCs. It is used to transfer the data between external devices and CPU.

### I/O Module Incorporation
It is incorporated into PLC in two ways:
1. **Fixed I/O:** It is a small unit that comes in one piece with processor, i.e., the I/O terminals cannot be changed in fixed I/O.
2. **Modular I/O:** It is packed together, i.e., there are several compartments of I/O module that are plugged together.

---

### Signal Categories
* **Discrete I/O:** Signal is discrete, such as ON/OFF, OPEN/CLOSE, energized/de-energized etc.
  * **Discrete I/O Inputs:** Push-buttons, selector switches, joy sticks, relay contacts, pressure switches, level switches, starter contacts, temperature switches, flow switches, limit switches, photo-electric switches, and proximity switches.
  * **Discrete I/O Outputs:** Light, relays, solenoids, starters, alarms, valves, heating elements, and motors.
* **Data I/O:** Complex system needs data, requires ADC/DAC.
  * **Data I/O Inputs:** Potentiometers, temperature transducers, level transducers, pressure transducers, humidity transducers, encoders, bar code readers, wind speed transducers.
  * **Data I/O Outputs:** Analog meters, digital meters, stepper motors (signals), variable voltage outputs, and variable current outputs.

---

### Input & Output Module Functions

* **Input Module functions:**
  * Reliable signal detection
  * Voltage adjustment of control voltage to logic voltage (common input voltage is 5V and 24V)
  * Protection of sensitive electronics from external voltages
  * Screening of signals
* **Output Modules functions:**
  * Voltage adjustment of logic voltages to control voltage (output voltage is 24V and 240V)
  * Protection of sensitive electronics from spurious voltages from the controller
  * Power amplification for actuation of control elements
  * Short-circuit and overload protection of output modules

---

### I/O Capacity

A factor that determines the size of a programmable controller is the controller’s I/O and capacity:
1. **Mini-Micro:** Usually 32 or less I/O, but may have up to 64.
2. **Small:** Usually 64 to 128 I/O, but may have up to 256.
3. **Medium:** Usually 256 to 512 I/O, but may have up to 1024.
4. **Large:** Usually 1024 to 2048 I/O, but may have many thousands more on very large units.

The I/Os may be directly connected to the PLC or may be in a remote location. I/Os in a remote location from the processor section can be hard wired back to the controller, multiplexed over a pair of wires, or sent by a fiber optic cable.

---

### Navigation
* [[plc optoisolator]]
* [[plc output types]]
