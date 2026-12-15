Indicates the condition of the microprocessor and controls its operations. Flag registers are also upward compatible since the 8086-80286 have 16bit registers and the 80386 and above have `EFLAGS` register (32 bits).

![[80386 eip eflags.jpg]]

* **`IOPL` (I/O Privilege level):** `IOPL` is used in protected mode operation to select the privilege level for I/O devices. If the current privilege level is higher or more trusted than the `IOPL`, I/O executed without hindrance. If the `IOPL` is lower than the current privilege level, an interrupt occurs, causing execution to suspend. Note that an `IOPL` is `00` is the highest or more trusted; if `IOPL` is `11`, it’s the lowest or least trusted.
* **`NT` (Nested Task):** The nested task flag is used to indicate that the current task is nested within another task in protected mode operation. This flag is set when the task is nested by software.
* **`RF` (Resume):** The resume flag is used with debugging to control the resumption of execution after the next instruction.
* **`VM` (Virtual Mode):** The `VM` flag bit selects virtual mode operation in a protected mode system.
* **Note:** All the other flag bit is having similar description as in [[8086 flag registers|8086 flag register]].

### Navigation
* [[80386 registers]]
* [[80386 privilege levels]]
* [[80386 virtual 8086 mode]]
