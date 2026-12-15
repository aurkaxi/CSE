![[8257 architecture.jpg]]

The internal architecture of 8257 has the following components:
1. DMA Channels (`0…3`)
2. Priority Resolver
3. Data Bus Buffer
4. Read Write Logic
5. Control Logic and Mode Set Register

### 1) DMA Channels (0…3)
* A single 8257 DMAC has 4 DMA Channels (`0…3`).
* Four I/O devices are connected on these DMA Channels, one on each.
* In the default priority mode (Fixed priority), Channel 0 is the highest and 3 is the lowest priority.
* Each Channel has 4 components: **Address Register, Terminal Count Register, DREQ** and **DACK**.

#### a) Address Register (16 bit)
* It is used to store the 16 bit memory address for the DMA Transfer.
* $\mu\text{P}$ initializes this register with the starting address of the DMA Transfer.
* Thereafter, as each byte is transferred the address gets incremented (or decremented, depending upon the mode selected by the programmer).

#### b) Terminal Count Register (16-bit)
* It is used to store the 14bit count of the DMA Transfer.
* The remaining higher two bits are used to decide the mode of DMA operation.
* $\mu\text{P}$ initializes this register with the 14 bit count (`N-1`) of the DMA Transfer.
* Thereafter, as each byte is transferred the count gets decremented.
* This repeats till the count becomes 0 also called Terminal Count (TC).

![[8257 count register.jpg]]

| Mode Bits | Mode Selected |
| :---: | :--- |
| `0 0` | DMA Verify Cycle |
| `0 1` | DMA Write Cycle (I/O to Memory) |
| `1 0` | DMA Read Cycle (Memory to I/O) |
| `1 1` | No action |

The higher two bits are used to select the mode. They can be used to give 3 different modes: DMA Verify, DMA Read, DMA Write.

* **DMA Read:** In this mode, when DMAC becomes the bus master, it transfers data from Memory to I/O. Hence in every transfer, the signals produced are **$\overline{\text{MEMR}}$ and $\overline{\text{IOW}}$**.
* **DMA Write:** In this mode, when DMAC becomes the bus master, it transfers data from I/O to Memory. Hence in every transfer, the signals produced are **$\overline{\text{IOR}}$ and $\overline{\text{MEMW}}$**.
* **DMA Verify:** In this mode, when DMAC becomes the bus master, it doesn’t really transfer any data. This mode is just used to verify the DMA process. The DMAC will issue a HOLD, will become bus master, issue the acknowledgement to the I/O device and so on. It just will not produce any read or write signals to perform any data transfer.

#### c) DREQ
* I/O device gives this signal to the DMAC to request a DMA transfer.

#### d) DACK
* It is given by DMAC to the I/O device, indicating that a DMA transfer is being performed.

### 2) Priority Resolver
Priority is needed when several DMA channels get request (`DREQ`) from I/O devices “simultaneously” for data transfer. Priority resolver decides which channel will be “serviced” first, and which one will become “pending”. There are two priority schemes: Fixed Priority and Rotating Priority.

#### Fixed Priority
* This is the Default Mode.
* Channel 0 is the highest priority and Channel 3 is the lowest.
* Fixed priority causes Domination.
* If Channel 0 and 1 keep requesting all the time then Channel 2 and 3 will starve and never get a chance. This is called Domination.
* To avoid this, we can use Rotating Priority.

#### Rotating Priority
* Here, once a channel is serviced it becomes the lowest priority.
* All channels below it rise up by one position in the priority order.
* As priorities move in a circular manner, it is called Rotating Priority.
* It gives every channel a fair chance of being high priority and hence prevents Domination.

**Before CH.0 is serviced (Active DMA request):**

| Priority | Channel |
| :--- | :--- |
| Highest | CH.0 |
| | CH.1 |
| | CH.2 |
| Lowest | CH.3 |

**After CH.0 is serviced:**

| Channel | Priority |
| :--- | :--- |
| CH.1 | Highest |
| CH.2 | |
| CH.3 | |
| CH.0 | Lowest |

### 3) Read Write Logic
* It mainly provides the read and write signals as well as the chip select signal.
* The read and write signals are connected to **$\overline{\text{IOR}}$, $\overline{\text{IOW}}$** of the $\mu\text{P}$.
* It also has address lines $A_3 \dots A_0$ used for internal selection of components as explained earlier in the pin descriptions.

### 4) Control Logic and Mode Set Register
* It generates the internal control signals for the DMAC.
* It also provides external signals such as HRQ (Hold), HLDA, AEN, ADSTB, TC, MARK etc. as explained earlier.
* Additionally, it has the Mode Set register.

#### Mode Set Register
![[8257 mode set register.jpg]]

* **Bit 0…3: Channel Enables**
  * `1`: Enable the respective DMA channel
  * `0`: Disable
* **Bit 4: Rotating Priority**
  * `1`: Rotating Priority
  * `0`: Fixed Priority
* **Bit 5: Extended Write**
  * `1`: Extended Write
  * `0`: Normal Write

##### Extended Write Mode
* Here the Write control signal gets activated one T-State in advance. This is similar to the Advanced write signals of 8086 Maximum Mode.
* Once the Write signal gets activated (goes low), the I/O device has to respond by Making `Ready Signal = 1` to indicate that it is ready for the transfer. A slow device may require additional time to get ready and hence this will force the DMAC to insert Wait states in between every cycle, thus making the whole operation slow.
* To avoid this, we use the extended write mode. Here, the Write signal goes low one T-state in advance hence the I/O gets a little extra time to become ready. This reduces the chances of inserting Wait states and hence prevents a slightly slow I/O device from making the whole DMA operation slow.

* **Bit 6: TC Stop**
  * `1`: Enable TC Stop mode
  * `0`: Disable

##### TC Stop Mode
* In this mode, the DMA operation stops once terminal count is reached.
* The Respective DMA channel enable bit automatically becomes 0.

* **Bit 7: Auto load**
  * `1`: Enable Auto Load Mode
  * `0`: Disable

##### Auto Load Mode
* This is a continuous self-reloading mode.
* It is applicable only for Channel 2.
* When this mode is selected the original count and address register values of Channel 2 are stored as a back up in Channel 3 registers.
* After every byte is transferred, Channel 2 registers keep changing but Channel 3 registers maintain the original values.
* When Channel 2 reaches TC, There is an Automatic reload of address and count information from Channel 3 registers to Channel 2 registers and the DMA transfer restarts. This mode is basically used to perform repetitive DMA transfers.

### 5) Data Bus Buffer
* It connects the external data bus of the system with the internal data bus of the DMAC, when the DMAC Chip is selected.
