* In its protected mode of operation, 80386DX provides a virtual 8086 operating environment to execute the 8086 programs.
* The real mode can also use to execute the 8086 programs along with the capabilities of 80386, like protection and a few additional instructions.
* Once the 80386 enters the protected mode from the real mode, it cannot return back to the real mode without a reset operation.
* Thus, the virtual 8086 mode of operation of 80386, offers an advantage of executing 8086 programs while in protected mode.
* The address forming mechanism in virtual 8086 mode is exactly identical with that of 8086 real mode.
* In virtual mode, 8086 can address 1Mbytes of physical memory that may be anywhere in the 4Gbytes address space of the protected mode of 80386.
* Like 80386 real mode, the addresses in virtual 8086 mode lie within 1Mbytes of memory.
* In virtual mode, the paging mechanism and protection capabilities are available at the service of the programmers.
* The 80386 supports multiprogramming, hence more than one programmer may be use the CPU at a time.
* Paging unit may not be necessarily enable in virtual mode, but may be needed to run the 8086 programs which require more than 1Mbyts of memory for memory management function.
* In virtual mode, the paging unit allows only 256 pages, each of 4Kbytes size.
* Each of the pages may be located anywhere in the maximum 4Gbytes physical memory.
* The virtual mode allows the multiprogramming of 8086 applications.
* The virtual 8086 mode executes all the programs at privilege level 3.
* Any of the other programmers may deny access to the virtual mode programs or data.
* Even in the virtual mode, all the interrupts and exceptions are handled by the protected mode interrupt handler.
* To return to the protected mode from the virtual mode, any interrupt or execution may be used.
* As a part of interrupt service routine, the `VM` bit may be reset to zero to pull back the 80386 into protected mode.

### Navigation
* [[80386 operating modes]]
* [[80386 pvam]]
* [[80386 eflags]]
