### Basic Hardware

A PLC consists of **five** major sections:

| No. | Section                                      |
| :-- | :------------------------------------------- |
| 1   | Power Supply                                 |
| 2   | Memory                                       |
| 3   | Central Processing Unit (CPU) / Logic Solver |
| 4   | I/O Interface                                |
| 5   | Programming Section                          |

PLC basic hardware:
```mermaid
block-beta
    columns 9
    S["Sensor"] space I["Input"] space L["Logic Solver"] space O["Output"] space A["Actuator"]
    space:9
    space:2 P["Program Loader"] space M["Memory"] space:4

    S --> I
    I --> L
    L --> O
    O --> A
    L <--> M
    P <--> M

    style S fill:none,stroke:none
    style A fill:none,stroke:none
```

---

### Detailed Block Diagram

![[plc architecture.png]]

* **Power Supply:** PLCs are generally powered from AC mains and power supply system converts AC voltages to required DC voltages.
* **Memory:** *Program memory* receives and holds program instructions. *Data memory* is used to temporarily hold data generated from processes or acquired through I/O devices.
* **Processor:** Is a microprocessor-based CPU and is the part of PLC that is capable of reading and executing program instructions and data.
* **Program Loader:** Is used to enter/change the user program into the memory and to monitor the program execution.

---

### Basic Components (Hardware, Firmware, Software)

* **Hardware:** Consists of the actual device technology, i.e. the PCBs, integrated modules, wires, battery, housing etc.
* **Firmware:** Is the software part, known as *executive software*, that is permanently installed and supplied by the PLC manufacturer. Programs are usually stored in ROM or EPROM.
  * PLC hardware does not differ significantly from computers. What makes the PLC special is the executive software. It is the internal program, provided by the manufacturer, which executes the user’s program.
  * The executive software determines:
    * what functions are available to the user’s program,
    * how the program is solved,
    * how the I/O is serviced,
    * what the PLC does during power up and down and fault conditions.
* **Software:** Is the user program. User programs are usually stored in the RAM.

---

### Basic Structure (4-Part View) & Buses

![[plc basic structure.jpg]]

A PLC is divided into 4 parts:
* Input/output module (I/O)
* Central Processing Unit (CPU)
* Memory
* Programming unit

![[plc buses architecture.jpg]]

#### Buses
* **Data buses:** Used for communicating data between elements.
* **Address buses:** Used to read the address of locations for accessing stored data.
* **Control buses:** Used for internal control action carried by the CPU.
* **System buses:** Used for communication between Input/output ports and input/output units.

---

### Navigation
* [[plc cpu]]
* [[plc memory]]
* [[plc power supply]]
* [[plc program loader]]
* [[plc io system]]
