To do 8-bit data transfer using the Ports A, B or C, 8255 needs to be in the IO mode.
* **I/O Command:** Used to select the Modes and Directions of all ports of 8255.

The bit pattern for the control word in the IO mode is as follows:

![[8255 io command.jpg]]

### Control Word Bit Format ($D_7 = 1$)
* **$D_7$ (Mode Set Flag):** `1 = Active` (`1 = I/O Mode`, `0 = BSR Mode`)
* **Group A:**
  * **$D_6, D_5$ (Mode Selection):** `00 = Mode 0`, `01 = Mode 1`, `1X = Mode 2`
  * **$D_4$ (Port A):** `1 = Input`, `0 = Output`
  * **$D_3$ (Port $C_U$, $PC_7–PC_4$):** `1 = Input`, `0 = Output`
* **Group B:**
  * **$D_2$ (Mode Selection):** `0 = Mode 0`, `1 = Mode 1`
  * **$D_1$ (Port B):** `1 = Input`, `0 = Output`
  * **$D_0$ (Port $C_L$, $PC_3–PC_0$):** `1 = Input`, `0 = Output`
