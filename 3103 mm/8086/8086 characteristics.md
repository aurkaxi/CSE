1. 8086 is a 16-bit microprocessor. It has 16 data lines ($D_0 - D_{15}$).
2. It consists of approximately 29000 transistors.
3. It is packaged in 40 pins DIP (Dual In-line Package).
4. It requires +5V power supply.
5. It can be operated at three clock frequencies such as:
    1. Standard 8086 runs at 5 MHz (Internal clock frequency).
    2. 8086-2 $\mu\text{P}$ runs at 8 MHz (Internal clock frequency).
    3. 8086-4 $\mu\text{P}$ runs at 4 MHz (Internal clock frequency).
        
6. An external clock generator or driver chip such as Intel-8284 is needed to generate the 8086 clock input signal. The 8086 MP divides the external clock connected at clock pin by 3 internally as follows:

| **8086 clock frequency need (internally)** | **8284** |
| ------------------------------------------ | -------- |
| 5 MHz                                      | 15 MHz   |
| 8 MHz                                      | 24 MHz   |
| 4 MHz                                      | 12 MHz   |
7. It has 20 address lines ($A_0 - A_{19}$). 16 address lines are multiplexed with the data lines ($AD_0 - AD_{15}$).
8. Memory addressing capacity is equal to: $2^{20} = 1,048,576 = 1\text{ Mbyte}$


• Data Bus Width: 16  
• Addressed Memory Size of: 1M
