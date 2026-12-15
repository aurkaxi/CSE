![[8255 mode 1 output.jpg]]

### Timing Diagram for Mode 1 Output Transfer
![[8255 mode 1 output timing.jpg]]

### Working
**Each port** uses **3 lines** of **Port C** for the following signals:
* **$\overline{\text{OBF}}$ (Output Buffer Full), $\overline{\text{ACK}}$ (Acknowledgement):** Handshake signals
* **$\text{INTR}$ (Interrupt):** Interrupt signal
* Additionally, the **$\overline{\text{WR}}$** signal of 8255 is also used.

**Handshaking** takes place in the following manner:
1. When the output port is empty (indicated by a high on the $\text{INTR}$ line), the **$\mu\text{P}$ writes data** on the output port by giving the **$\overline{\text{WR}}$** signal.
2. As soon as the **$\overline{\text{WR}}$** operation is complete, the **8255 makes the $\text{INTR}$ low,** indicating that the $\mu\text{P}$ should **wait.** This **prevents** the $\mu\text{P}$ from **sending more data** to the 8255 and **hence data loss** is prevented.
3. **8255** also **makes** the **$\overline{\text{OBF}}$ low** to indicate to the output peripheral that **data** is **available** on the data bus.
4. The **peripheral accepts** the **data** and sends an acknowledgement by making the **$\overline{\text{ACK}}$ low.** The **data byte** is **thus transferred** to the peripheral.
5. Now, the **$\overline{\text{OBF}}$** and **$\overline{\text{ACK}}$** lines **go high.**
6. The **$\text{INTR}$** line **becomes high** to **inform** the **$\mu\text{P}$** that **another byte** can be **sent,** i.e. the output port is empty.

This process is repeated for further bytes.
