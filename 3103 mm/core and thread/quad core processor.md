# Quad-Core Processor

A **quad-core processor** is a single integrated-circuit chip containing **four independent processing units (cores)** that read and execute CPU instructions (such as add, move data, and branch) simultaneously, operating alongside on-chip cache, memory management, and I/O interfaces.

---

### Key Features of a Quad-Core Processor

1. **Four Independent Cores (True Parallel Processing):**
   * Each of the four cores can execute its own instruction stream concurrently, enabling **parallel multithreading** across multiple tasks or threads at the same time (unlike single-core Hyper-Threading, which only simulates two logical cores on one physical execution unit).
2. **Multi-Level Cache Hierarchy (L1, L2, L3):**
   * **L1 Cache:** Smallest and fastest; typically each core has its **own dedicated L1 cache**.
   * **L2 Cache:** Larger than L1; implemented either per-core, shared between pairs of cores, or shared across all four cores depending on the architecture.
   * **L3 Cache:** Largest on-die cache (when present), **shared across all four cores** to reduce slow main-memory accesses.
3. **Improved Multitasking & Heavy Workloads:**
   * Handles multithreaded and resource-intensive applications (such as video editing, 3D animations, gaming, and heavy graphics) significantly faster than dual-core or single-core processors.
4. **Performance Factors:**
   * Overall speed depends on **number of cores**, **clock speed (GHz)**, and **cache size/hierarchy**—along with whether the software is written to take advantage of multithreading.
5. **Higher Power & Heat Output:**
   * Because four cores run concurrently, resource utilization, power consumption, and heat generation are higher than in dual-core processors, requiring adequate cooling and supporting hardware.

---

### Dual-Core vs. Quad-Core Comparison

| Feature | Dual-Core | Quad-Core |
| :--- | :--- | :--- |
| **Number of Cores** | 2 independent cores | 4 independent cores |
| **Parallel Computing** | Limited concurrency | Full 4-way parallel processing |
| **Power & Heat** | Lower power, less heat | Higher power use and heat dissipation |
| **Heavy Graphics / Video Editing** | Weak for heavy workloads | Well-suited for heavy graphics, video editing, and animations |

---

### Navigation
* [[multicore]]
* [[core i3 vs i5 vs i7]]
