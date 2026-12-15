### Rotating Priority Modes
There are two rotating priority modes: Automatic Rotation and Specific Rotation.

---

### Automatic Rotation Mode (Equal Priority Devices)
This is a rotating priority mode. It is preferred when several interrupt sources are of equal priority.

In this mode, a device, after being serviced, receives the lowest priority, so a device requesting an interrupt will have to wait, in the worst case until each of 7 other devices are serviced at most once. All other priorities rotate subsequently.
* **Example:** If IR2 has just been serviced, it will get the lowest priority.

There are two ways to accomplish Automatic Rotation using OCW2:
1. **Rotation on Non-Specific EOI Command:** ($R = 1$, $SL = 0$, $EOI = 1$)
2. **Rotate in Automatic EOI Mode:** Set by ($R = 1$, $SL = 0$, $EOI = 0$) and cleared by ($R = 0$, $SL = 0$, $EOI = 0$).

---

### Specific Rotation Mode (Specific Priority)
It is also a rotating priority mode, but here the user can select any IR level for lowest priority, and thus fix all other priorities; i.e., if IR5 is programmed as the bottom priority device, then IR6 will have the highest one.

* **Set Priority Command (OCW2):** $R = 1$, $SL = 1$, and $L_0$–$L_2$ is the binary priority level code of the bottom priority device. Internal status is updated by software control during OCW2, and it is independent of the End of Interrupt (EOI) command.
* **Rotate on Specific EOI Command (OCW2):** Priority changes can be executed during an EOI command using ($R = 1$, $SL = 1$, $EOI = 1$, and $L_0$–$L_2 =$ IR level to receive bottom priority).
