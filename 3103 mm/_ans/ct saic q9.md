# CT SAIC — Q9: PLC Ladder Program for Traffic Light System

**Question:** Write a ladder program to control a traffic light system using three indicator lights: Red, Yellow, and Green with their usual meaning.

---

## 1. System Logic & Timing Sequence
The three indicator lights operate in a continuous repeating cycle:
1. **Red Light (`RED`):** Stop — ON for **10 s** (timed by `T:1`).
2. **Green Light (`GREEN`):** Go — ON for **10 s** after Red finishes (timed by `T:2`).
3. **Yellow Light (`YELLOW`):** Caution / Prepare to Stop — ON for **5 s** after Green finishes (timed by `T:3`).
4. Once `T:3` finishes (`T:3/DN = 1`), all cascaded timers reset and the cycle repeats automatically from **Red** until `STOP` is pressed.

*(Note: Preset durations are example values and can be adjusted as needed.)*

---

## 2. I/O and Timer Addressing

| Element | Type | Address / Tag | Function |
| :--- | :--- | :--- | :--- |
| **Start Push Button** | Input (NO) | `I:0/0` (`START`) | Starts the traffic light cycle |
| **Stop Push Button** | Input (NC) | `I:0/1` (`STOP`) | Stops the cycle and turns off all lights |
| **Run Latch** | Internal Bit | `B3:0/0` (`RUN`) | Keeps the system running after `START` is released |
| **Timer 1 (Red)** | `TON` Timer | `T:1` (Preset = 10 s) | Times the Red light duration (`T:1/TT`, `T:1/DN`) |
| **Timer 2 (Green)** | `TON` Timer | `T:2` (Preset = 10 s) | Times the Green light duration (`T:2/TT`, `T:2/DN`) |
| **Timer 3 (Yellow)** | `TON` Timer | `T:3` (Preset = 5 s) | Times the Yellow light duration (`T:3/TT`, `T:3/DN`) |
| **Red Light** | Output | `O:0/0` (`RED`) | Indicator for Stop |
| **Green Light** | Output | `O:0/1` (`GREEN`) | Indicator for Go |
| **Yellow Light** | Output | `O:0/2` (`YELLOW`) | Indicator for Caution |

---

## 3. Ladder Diagram

```text
Rung 0: Master Start / Stop Latch
|   START (I:0/0)       STOP (I:0/1)           RUN (B3:0/0)  |
|----] [------+------------]/[---------------------( )-------|
|             |                                              |
|  RUN (B3:0/0)|                                             |
|----] [------+                                              |

Rung 1: Timer 1 (Red Duration - 10 s)
|   RUN (B3:0/0)         T:3/DN            +-------------+   |
|----] [------------------]/[--------------| TON   T:1   |---|
|                                          | Preset: 10s |   |
|                                          +-------------+   |

Rung 2: Timer 2 (Green Duration - 10 s, cascaded from T:1)
|   RUN (B3:0/0)         T:1/DN            +-------------+   |
|----] [------------------] [--------------| TON   T:2   |---|
|                                          | Preset: 10s |   |
|                                          +-------------+   |

Rung 3: Timer 3 (Yellow Duration - 5 s, cascaded from T:2)
|   RUN (B3:0/0)         T:2/DN            +-------------+   |
|----] [------------------] [--------------| TON   T:3   |---|
|                                          | Preset: 5s  |   |
|                                          +-------------+   |

Rung 4: Red Light Output
|   RUN (B3:0/0)         T:1/TT                 RED (O:0/0)  |
|----] [------------------] [----------------------( )-------|

Rung 5: Green Light Output
|   RUN (B3:0/0)         T:2/TT               GREEN (O:0/1)  |
|----] [------------------] [----------------------( )-------|

Rung 6: Yellow Light Output
|   RUN (B3:0/0)         T:3/TT              YELLOW (O:0/2)  |
|----] [------------------] [----------------------( )-------|
```

---

## 4. Rung-by-Rung Explanation
* **Rung 0 (Latch):** Pressing `START` energizes `RUN`, which latches itself through the parallel `RUN` contact. Pressing `STOP` breaks the latch and turns off the system.
* **Rung 1 (`T:1`):** When `RUN` is TRUE and `T:3/DN` is FALSE, `T:1` begins counting up to 10 s. While counting, its Timer Timing bit (`T:1/TT`) is TRUE; once 10 s elapses, its Done bit (`T:1/DN`) becomes TRUE.
* **Rung 2 (`T:2`):** Enabled as soon as `T:1/DN` becomes TRUE, counting 10 s for the Green phase (`T:2/TT` is TRUE while counting, then `T:2/DN` becomes TRUE).
* **Rung 3 (`T:3`):** Enabled as soon as `T:2/DN` becomes TRUE, counting 5 s for the Yellow phase (`T:3/TT` is TRUE while counting). When `T:3` finishes, `T:3/DN` becomes TRUE, which opens the NC `T:3/DN` contact in Rung 1 on the next scan—resetting `T:1`, `T:2`, and `T:3` to restart the cycle.
* **Rungs 4–6 (Indicator Outputs):** Each light is energized by its corresponding timer's `TT` bit (`T:1/TT` for Red, `T:2/TT` for Green, `T:3/TT` for Yellow), ensuring only one light is ON at a time.

---

### Navigation
* [[_ct saic]]
* [[plc ladder diagram]]
* [[plc timer]]
* [[plc timer example]]
