1. The block diagram of traditional computer and microcomputer:
	1. Traditional computer: ALU+Control unit = CPU
		```mermaid
		block-beta
			columns 5
			IN["Input"]
			space:1
			block:CPU
				columns 1
				ALU["Arithmetic Logic Unit<br>(ALU)"]
				CU["Control Unit"]
			end
			space:1
			OUT["Output"]
		
			space:2
			MEM["Memory"]
			space:2
		
			ALU --> CU
			CU --> ALU
			IN --> CU
			CU --> OUT
			CU --> MEM
			MEM --> CU
		
			style CPU stroke-dasharray: 5 5,fill:none
			style LBL fill:none,stroke:none
		```
	2. Microcomputer:
		```mermaid
		block-beta
		    columns 3
		    IN["Input"]
		    MP["Micro-<br>processor"]
		    OUT["Output"]
		
		    space
		    MEM["Memory"]
		
		    IN --> MP
		    MP --> OUT
		    MP --> MEM
		    MEM --> MP
		```
1. The CPU of a microcomputer possesses only microprocessor, but the CPU of traditional computer possesses not only microprocessor but also some additional device.
2. Microcomputer is a version of computer, but traditional computer is the latest version of the microcomputer. 
3. For traditional computer cost is high, for microcomputer cost is low.
4. The size of a traditional computer is larger than that of a microcomputer.