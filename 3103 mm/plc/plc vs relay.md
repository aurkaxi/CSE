A **relay-based system** implements control logic physically using hardwired electromechanical coils, contacts, timers, and counters, whereas a **PLC-based system** executes software-defined logic stored in memory over a continuous scan cycle (**read inputs → execute logic → write outputs**).

---

### Comparison: PLC-Based System vs. Relay-Based System

| Parameter | PLC-Based System | Relay-Based System |
| :--- | :--- | :--- |
| **Logic Implementation** | Software-defined logic stored in memory (scan cycle: read inputs → execute → write outputs). | Hardwired physical interconnections of electromechanical coils and contacts. |
| **Reliability & Wear** | Solid-state internal relays; no mechanical contact arcing or wear. | Mechanical contacts arc slightly on each open/close, causing contact wear and eventual failure. |
| **Wiring Complexity** | Minimal wiring (e.g., a PLC relay output card sends **1 wire** to the output device). | Extensive point-to-point wiring (each physical relay needs a **minimum of 4 wires** to operate). |
| **Physical Size** | Compact; relays, timers, and counters are internal. Cabinet can be **1/3 the size** (or smaller) of a relay panel. | Large cabinets required to house all physical relays, timers, counters, and wiring. |
| **Modification & Expandability** | Easy and fast; logic changes or new timers/counters are added in software. | Difficult and costly; requires installing new physical components and rewiring. |
| **Troubleshooting & Diagnostics** | Built-in software/HMI diagnostics; technicians can inspect the program directly. | Harder fault detection; requires manual tracing (e.g., multimeter) across dense wiring. |
| **Cost** | Higher upfront hardware cost for very simple setups, but lower long-term maintenance and total cost of ownership for complex systems. | Lower upfront cost for simple, fixed circuits, but higher installation, upgrade, and labor costs as complexity grows. |

---

### Navigation
* [[plc]]
* [[plc ladder diagram]]
