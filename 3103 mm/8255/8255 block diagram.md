![[8255 block diagram.jpg]]

The architecture of 8255 can be divided into the following parts:

### 1) Data Bus Buffer
* This three-state bi-directional 8-bit buffer is used to interface the 8255 to the system data bus.
* Data is transmitted or received by the buffer upon execution of input or output instructions by the CPU.
* Control words and status information are also transferred through the data bus buffer.

### 2) Read/Write Control Logic
It accepts address and control signals from the $\mu\text{P}$. The Control signals determine whether it is a read or a write operation and also select or reset the 8255 chip.

| Signal | Description |
| :--- | :--- |
| **$\overline{\text{RD}}$ (READ)** | This is an active low signal that enables Read operation. When signal is low MPU reads data from selected I/O port of 8255A. |
| **$\overline{\text{WR}}$ (WRITE)** | This is an active low signal that enables Write operation. When signal is low MPU writes data into selected I/O port or control register. |
| **RESET** | This is an active high signal, used to reset the device. That means clear control registers. |
| **$\overline{\text{CS}}$** | This is Active Low signal. When it is low, then data is transfer from 8085 CS signal is the master Chip Select. $A_0$ and $A_1$ specify one of the I/O ports or control register. |

The Address bits ($A_1, A_0$) are used to select the Ports or the Control Word Register as shown:

| For 8255 $A_1\ A_0$ | For 8086 $A_2\ A_1$ | Selection | Sample address |
| :---: | :---: | :--- | :--- |
| `0 0` | `0 0` | Port A | `80 H` (i.e. `1000 0000`) |
| `0 1` | `0 1` | Port B | `82 H` (i.e. `1000 0010`) |
| `1 0` | `1 0` | Port C | `84 H` (i.e. `1000 0100`) |
| `1 1` | `1 1` | Control Word | `86 H` (i.e. `1000 0110`) |

### 3) Group A and Group B Controls
* The functional configuration of each port is programmed by the systems software. In essence, the CPU "outputs" a control word to the 8255.
* The control word contains information such as "mode", "bit set", "bit reset", etc., that initializes the functional configuration of the 8255.
* Each of the Control blocks (Group A and Group B) accepts "commands" from the Read/Write Control logic, receives "control words" from the internal data bus and issues the proper commands to its associated ports.
* **Group A Control:** This Control block controls Port A and Port C Upper i.e. $PC_7–PC_4$. It accepts Control signals from the Control Word and forwards them to the respective Ports.
* **Group B Control:** This Control block controls Port B and Port C Lower i.e. $PC_3–PC_0$. It accepts Control signals from the Control Word and forwards them to the respective Ports.

### 4) Port A, Port B, Port C
* The 8255 contains three 8-bit ports (A, B, and C).
* All can be configured to a wide variety of functional characteristics by the system software but each has its own special features or "personality" to further enhance the power and flexibility of the 8255.
* These are 8-bit Bi-directional Ports. They can be programmed to work in the various modes as follows:

| Port | Mode 0 | Mode 1 | Mode 2 |
| :--- | :---: | :---: | :---: |
| **Port A** | Yes | Yes | Yes |
| **Port B** | Yes | Yes | **No** *(Mode 0 or Mode 1)* |
| **Port C** | Yes | **No** *(Handshake signals)* | **No** *(Handshake signals)* |

ONLY Port C can also be programmed to work in Bit Set reset Mode to manipulate its individual bits.
