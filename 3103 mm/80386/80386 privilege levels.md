![[80386 privilege levels.jpg]]

* There are four types of privilege levels:
  * `00` - kernel level (highest privilege level)
  * `01` - OS services
  * `10` - OS extensions
  * `11` - Applications (lowest privilege level)
* Each task assigned a privilege level, which indicates the priority or privilege of that task.
* It can only change by transferring the control, using gate descriptors, to a new segment.
* A task executing at level 0, the most privileged level, can access all the data segment defined in GDT and LDT of the task.
* A task executing at level 3, the least privileged level, will have the most limited access to data and other descriptors.
* The use of rings allows for system software to restrict tasks from accessing data.
* In most environments, the operating system and some device drivers run in ring 0 and applications run in ring 3.

### Navigation
* [[80386]]
* [[80386 eflags]]
