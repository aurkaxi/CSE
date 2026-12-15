Timers/counters instructions result in internal outputs that provide the same functions as hardware timers/counters. These are used to activate or deactivate a device after expired intervals/counts. Both of these require an accumulator register to store the elapsed count/time and a register to store the preset value.

Timers can be linked together, the term is *cascade*, to give larger delay times than is possible with just one timer.

Timers are output instructions that are internal to the PLC. These are capable of providing timed control of devices that they activate or deactivate.

EN 61131-3 defines **3** types of timer function blocks:

1. **TP:** Pulse Timing
2. **TON:** On-delay timing
3. **TOF:** Off-delay timing

The length of the time delay is determined by specifying a **Preset** value. Timer is enabled when the rung conditions become TRUE. Once enabled, it automatically counts up until it reaches the preset value and then goes TRUE.

---

### Timer Instruction Parameters
![[plc timer.png]]

* **T : 1 -** timer address, where *1st* address holds the status bits EN, TT, & DN; *2nd* address holds preset value and the *3rd* address holds accumulator to hold the current value.
* **EN -** bit is TRUE as long as the timer rung is TRUE.
* **TT -** bit is TRUE as long as the timer is counting.
* **DN -** bit is TRUE when the timer is done.

---

### Navigation

* [[plc timer example]]
