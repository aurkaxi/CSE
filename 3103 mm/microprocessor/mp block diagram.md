```mermaid
block-beta
    columns 4
    block:MP:2
        columns 2
        ALU["ALU"]
        REG["Register Array"]
        CU["Control Unit"]:2
    end
    space
    block:EXT
	    columns 1
	    MEM["Memory"]
	    IO["Input / Output"]
	end

    MP <--> MEM
    MP <--> IO
    
    style EXT fill:none,stroke:none
```
