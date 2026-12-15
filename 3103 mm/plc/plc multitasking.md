Some PLCs are capable of executing multiple tasks with a single processor. User program assigns I/O for each task separately.

Multitasking may take several forms:
* **Time driven -** it is possible to configure the processor to run each task on periodic time intervals. Hence, the time-critical job, such as the portion of that controls high-speed motions or machine fault detection, to run faster than the noncritical portions, such as servicing indicator lights.
* **Event driven or Interrupt driven -** user defines a particular event, such as an input changing state or an output turning off, that causes each tasks to run.
