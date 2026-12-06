### DCF Timing Diagram (ASCII)

![[dcf.png]]
### Step-by-Step Timing & Contention Events

- **F's First Access:** After `E` finishes `ACK` to `F`, `F` waits **DIFS** and accesses the medium first.
    
- **Contention & Back-Off (`A` and `D`):** Once the channel is free after `F`'s exchange, `A` (to `B`) and `D` (to `C`) both wait **DIFS**, then count down back-off slots:
    
    - **D:** counts down **5** slots (`5 → 4 → 3 → 2 → 1 → 0`) and wins the medium first.
        
    - **A:** counts down **5** of its **8** slots (`8 → 7 → 6 → 5 → 4 → 3`), then **freezes** at **3** slots remaining when `D` transmits.
        
- **D's Exchange (`D ↔ C`):**
    
    1. **D → C (`RTS`):** `D` sends `RTS` to `C` (carrying duration for `CTS + DATA + ACK + 3×SIFS`). Neighbors `A`, `B`, and `E` overhear `RTS` and set **NAV** (freezing `A`'s timer at `3` slots).
        
    2. **SIFS → C → D (`CTS`):** After **SIFS**, `C` replies with `CTS` to `D` (carrying remaining duration; `D` is `C`'s neighbor, while `A` and `B` are not neighbors of `C`).
        
    3. **SIFS → D → C (`DATA`):** After **SIFS**, `D` transmits `DATA` to `C`.
        
    4. **SIFS → C → D (`ACK`):** After **SIFS**, `C` returns `ACK` to `D`, completing `D`'s frame exchange and clearing **NAV**.
        
- **A's Subsequent Exchange (`A ↔ B`):** After **DIFS** and `A`'s remaining **3** back-off slots (`3 → 2 → 1 → 0`), `A` sends `RTS` to `B` → **SIFS** → `B` sends `CTS` → **SIFS** → `A` sends `DATA` → **SIFS** → `B` sends `ACK`.