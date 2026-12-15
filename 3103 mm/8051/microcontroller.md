A **microcontroller** is an integrated chip that is often part of an embedded system. It includes a CPU, RAM, ROM, I/O ports, and timers like a standard computer, but because it is designed to execute only a single specific task to control a single system, it is much smaller and simplified so that it can include all the functions required on a single chip.

A **Microcontroller ($\mu\text{C}$)** is simply a Microprocessor ($\mu\text{P}$) along with the memory subsystem and I/O components, all built on a single chip.

### Building Blocks of a Microcontroller

#### 1. Memory Unit
Memory is part of the microcontroller whose function is to store data.
* Memory consists of all memory locations, and addressing is selecting one of them.
* Besides reading from a memory location, memory must also provide for writing onto it using a control line designated as $\text{R}/\overline{\text{W}}$ (read/write): if $\text{R}/\overline{\text{W}} = 1$, reading is done; if opposite is true, writing is done on the memory location.

![[microcontroller memory unit.png]]

#### 2. Central Processing Unit (CPU)
The block that has a built-in capability to multiply, divide, subtract, and move its contents from one memory location onto another is called the **Central Processing Unit (CPU)**. Its memory locations are called **registers**, whose role is to help with performing various mathematical or other operations with data.

![[microcontroller cpu.png]]

#### 3. Bus
A **bus** is the path through which data goes from one block to another. Physically, it represents a group of 8, 16, or more wires. There are two types of buses:
* **Address bus:** Consists of as many lines as the amount of memory to address; serves to transmit addresses from CPU to memory.
* **Data bus:** As wide as the data (e.g., 8 bits); connects all blocks inside the microcontroller.

![[microcontroller bus.png]]

#### 4. Input-Output Unit
The memory locations connected to the data bus on one end and to the output/external lines (seen as pins on the electronic component) on the other end are called **ports**. There are input, output, or bi-directional ports. When working with a port, it acts like a memory location: first choose which port to work with, then send data to or take data from the port.

![[microcontroller io unit.png]]

#### 5. Serial Communication
To reduce the number of lines over long distances without losing functionality, serial communication uses three lines: one line for sending data, one for receiving, and a reference line for both input and output sides.
* Rules of exchange of data are called a **protocol** (such as NRZ — Non-Return to Zero: idle at logic `1`, start with logic `0` for period $T$, send data bits from lowest value to highest value each for period $T$, and return to logic `1` after the 8th bit).
* With separate lines for receiving and sending, it is possible to receive and send data at the same time (**full-duplex mode**). Unlike parallel transmission, data moves bit by bit.

![[microcontroller serial unit.png]]

#### 6. Timer Unit
The basic unit of the timer is a **free-run counter**, which is a register whose numeric value increments by one in even intervals. By taking its value during periods $T_1$ and $T_2$, we can determine how much time has elapsed (giving information about time, duration, protocol, etc.).

![[microcontroller timer unit.png]]

#### 7. Watchdog
If a microcontroller stops executing the program or starts working incorrectly due to interference, a **watchdog** (another free-run counter) solves the problem without needing a manual reset button. The program writes a zero to it every time it executes correctly; if the program gets stuck, zero is not written, and the counter resets the microcontroller upon achieving its maximum value, restarting execution.

![[microcontroller watchdog.png]]

#### 8. Analog to Digital Converter (ADC)
Since peripheral signals are often analog rather than binary (`0` and `1`), an **A/D converter** block converts an analog value to a binary number and forwards it through to the CPU block for processing.

![[microcontroller adc.png]]

### Physical Configuration & Complete Block Diagram
All inner blocks are assembled into an electronic component where thin **bonding lines** connect the inner blocks with the outside pins on the microcontroller housing.

![[microcontroller.png]]
