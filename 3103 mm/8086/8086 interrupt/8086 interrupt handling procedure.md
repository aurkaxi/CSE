1. complete instruction & identify vector
	1. the 8086 finishes the instruction currently in progress.
	2. if `INTR` (when `IF=1`) the cpu sends two `INTA` pulses.
		1. first to acknowledge and signal the external device to prepare 
		2. second reads the 8-bit vector number `N`
	3. if `NMI` or software/internal: `N` is already known (`N=2` for `NMI`, or `n` from the instruction)
2. save state & disable maskable interrupts
	1. The μP will PUSH Flag register into the Stack. 
	   $SS:[SP–1], SS:[SP-2] <- Flag$ 
	   $SP <- SP – 2$ 
	2. Clear IF and TF in the Flag register and thus disables INTR interrupt. 
	   $IF <- 0, TF <- 0$ 
	3. PUSH CS into the Stack. 
	   $SS:[SP–1], SS:[SP-2] <- CS$
	   $SP <- SP – 2$
	4. PUSH IP into the Stack. 
	   $SS:[SP–1], SS:[SP-2] <- IP$
	   $SP <- SP – 2$
3. jump to IRS via IVT
	1. Load new IP from the IVT 
	   $IP <- [N xx 4], [N xx 4 + 1]$
	2. Load new CS from the IVT 
	   $IP <- [N xx 4 + 2], [N xx 4 + 3]$
	3. Since CS and IP get new values, control shifts to the address of the ISR and the ISR thus begins. At the end of the ISR the μP encounters the `IRET` instruction and returns to the main program in the following steps. 
4. return to main program: `IRET` reversses the stack operations.
	1. The μP will restore IP from the stack 
	   $IP <- SS:[SP], SS:[SP+1]$ 
	   $SP <- SP + 2$ 
	2. The μP will restore CS from the stack 
	   $CS <- SS:[SP], SS:[SP+1]$ 
	   $SP <- SP + 2$
	3. The μP will restore FLAG register from the stack
	   $Flag <- SS:[SP], SS:[SP+1]$ 
	   $SP <- SP + 2$

| stack pointer   | data   |
| --------------- | ------ |
| sp - 6 (new SP) | IP_L   |
| sp - 5          | IP_H   |
| sp - 4          | CS_L   |
| sp - 3          | CS_H   |
| sp - 2          | Flag_L |
| sp - 1          | Flag_H |
| sp (initial)    | xx     |
![[8086 interrupt handling diagram.png]]
