# 8051 ADC Interfacing (ADC 0809 with LM35)

### 8-bit ADC 0809 Pin Diagram

![[adc 0809 pin diagram.png]]

| Pin / Signal | Description |
| :--- | :--- |
| **`Vin(0) ... Vin(7)`** | 8 analog input voltages |
| **`+Vref`, `-Vref`** | Reference voltage range |
| **`8-bit data o/p`** | Digital data output after conversion |
| **`C`, `B`, `A`** | 3 bits to select 1 input channel out of 8 options |
| **`ALE`** | Latch channel number |
| **`SOC`** | Start of conversion |
| **`EOC`** | End of conversion |
| **`OE`** | Output enable |
| **`CLK`** | Clock required for conversion using successive approximations (typically ~`1 MHz`) |
| **`Vcc`, `Gnd`** | Power supply (Total 28 pins) |

---

### LM35 Temperature Sensor

![[lm35 temperature sensor.png]]

* Calibrated directly in Celsius (Centigrade)
* Linear `+10 mV/°C` scale factor
* `0.5°C` ensured accuracy (at `25°C`)
* Rated for full `-55°C` to `150°C` range
* Suitable for remote applications
* Low-cost due to wafer-level trimming
* Operates from `4 V` to `30 V`
* Less than `60 µA` current drain

---

### ADC 0809 Interfacing & Temperature Sensing Program
**Question:** Interface an 8-channel 8-bit ADC (`ADC 0809`) to 8051. Write a program to sense the temperature in all channels and store them from RAM location `20H` onwards.

![[8051 adc 0809 interfacing.png]]

#### Explanation
1. **ADC 0809** is an 8-channel, 8-bit ADC. It converts analog voltage input into an 8-bit digital data output.
2. To select one input out of 8 options, there are three select lines (`C`, `B`, and `A`).
3. Put a channel number on these lines (`0...7`) and latch it using `ALE`.
4. Give `SOC` indicating start of conversion.
5. The channel voltage is internally sampled and held into a capacitor.
6. Conversion takes place internally using the **Successive Approximations Algorithm**.
7. Reference voltage for conversion is provided using `+Vref` and `-Vref`.
8. The clock supply needed for conversion is given through `CLK` (typically ~`1 MHz`).
9. The end of conversion is indicated by the ADC using the `EOC` signal.
10. Give the `OE` signal enabling 8-bit data output from the ADC to a port of 8051.
11. This data can be compared, stored, or processed by the microcontroller.
12. The process is repeated for subsequent channels by changing the channel number.
13. ADCs are widely used in **Data Acquisition Systems** (temperature sensing, voice recording, speed sensing, etc.).

#### Algorithm
1. Initialise `P1` as input (for accepting data from ADC) and `P0` as input (for accepting `EOC`).
2. Initialise `R7 = 08H` (loop count for 8 channels), `R6 = 00H` (channel number), `R0 = 20H` (RAM pointer).
3. Make `ALE = 0`, `SOC = 0`, and `OE = 0`.
4. Put channel number on `P2`.
5. Make `ALE = 1`, call a `10 ms` delay, then make `ALE = 0`.
6. Make `SOC = 1` to start conversion.
7. Wait for `EOC` to become `1`.
8. Make `OE = 1` to get data into `P1`.
9. Store the data into RAM location pointed by `R0`.
10. Increment `R6` (next channel) and `R0` (next RAM location).
11. Decrement `R7` and loop for all 8 channels.

#### Program
```asm
        MOV P1, #0FFH       ; P1 <- input port (data input)
        MOV P0, #0FFH       ; P0 <- input port (EOC input)
        MOV R7, #08H        ; R7 <- 08H (Loop count, 8 channels)
        MOV R6, #00H        ; R6 <- 00H (Channel number)
        MOV R0, #20H        ; R0 <- 20H (Pointer to Internal RAM location 20H)

Back:   CLR P3.0            ; Make ALE = 0
        CLR P3.1            ; Make SOC = 0
        CLR P3.2            ; Make OE = 0
        MOV P2, R6          ; P2 <- Channel Number
        SETB P3.0           ; Make ALE = 1
        ACALL Delay         ; Call 10 ms delay to latch channel number
        CLR P3.0            ; Make ALE = 0
        SETB P3.1           ; Make SOC = 1

Wait:   JNB P0.0, Wait      ; Wait for EOC to become 1
        SETB P3.2           ; Make OE = 1
        MOV A, P1           ; Read converted data into A register
        MOV @R0, A          ; Store converted data into Internal RAM pointed by R0
        INC R6              ; Increment Channel number
        INC R0              ; Increment location pointer
        DJNZ R7, Back       ; Loop for all 8 channels

Here:   SJMP Here           ; End the program
```
