1. 8255 is a **programmable peripheral interface.** It is used to interface microprocessor with I/O devices via three ports: PA, PB, PC. **All ports are 8-bit and bidirectional.**
2. 8255 transfers data with the microprocessor through its **8-bit data bus.**
3. The **two address lines** $A_1$ and $A_0$ are used to make **internal selection** in 8255. They can have 4 options, selecting PA, PB, PC or the control word. The ports are selected to transfer data. The Control word is selected to send commands.
4. **Two commands** can be sent to 8255, called the I/O command and the BSR command. **I/O command** is used to initialize the **mode and direction** of the ports. **BSR command** is used to **set or reset a single line** of Port C.
5. 8255 has **three operational modes** of data transfer.
6. **Mode 0** is a **simple data transfer** mode. It does not perform handshaking but all three ports are available for data transfer.
7. **Mode 1** performs **unidirectional handshaking.** That makes transfers more reliable. Port C lines are used by Port A and Port B to perform Handshaking.
8. **Mode 2** performs **bidirectional handshaking.** Only Port A can operate in Mode 2. At that time Port B can operate in Mode 1 or Mode 0. Port C lines are again used up for performing Handshaking for Port A and Port B.
![[8255 interfacing.jpg]]