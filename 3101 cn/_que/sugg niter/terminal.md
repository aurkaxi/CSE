### Hidden Terminal Problem

- **Cause:** Node `A` and Node `C` are out of each other's radio range, but both can reach Node `B`.
    
- **Effect:** `A` senses the channel idle (cannot hear `C`), transmits to `B` simultaneously with `C`, and causes a **collision at `B`**, corrupting frames.
    

### Exposed Terminal Problem

- **Cause:** Node `B` is transmitting to Node `A`; Node `C` hears `B` (channel looks busy) and wants to transmit to Node `D` (out of `B`'s range).
    
- **Effect:** `C` defers unnecessarily even though `D` would not suffer interference from `B`, reducing **channel utilization**.
    

### Overcoming the Hidden Terminal Problem: RTS / CTS + NAV

1. **RTS (Request to Send):** Sender `A` sends a short `RTS` frame to receiver `B` specifying the upcoming transmission duration.
    
2. **CTS (Clear to Send):** Receiver `B` replies with `CTS` containing the remaining duration.
    
3. **NAV (Network Allocation Vector):** Neighboring nodes that hear `CTS` (including hidden node `C`) set their `NAV` timer and **defer transmission** for the reserved duration, preventing collisions at `B`.
    
4. **Data & ACK:** `A` sends `DATA` to `B`, and `B` returns `ACK` cleanly.
    

### Quick Comparison

| **Aspect**     | **Hidden Terminal**                         | **Exposed Terminal**                                                      |
| -------------- | ------------------------------------------- | ------------------------------------------------------------------------- |
| **Core Issue** | Collisions at receiver from unseen senders. | Unnecessary transmission deferral by sender.                              |
| **Impact**     | Corrupted frames and retransmissions.       | Lower throughput / wasted airtime.                                        |
| **Mitigation** | **RTS / CTS** handshake + **NAV** timers.   | Power control, directional antennas, or ignoring non-interfering signals. |