organization of mp based system:
```mermaid
flowchart LR
    subgraph MP["Microprocessor"]
        direction TB
        subgraph TOP[" "]
            direction LR
            ALU["ALU"] ~~~ REG["Register Array"]
        end
        CU["Control Unit"]
        TOP ~~~ CU
    end

    subgraph BUS_COL[" "]
        direction TB
        IO["I / O"]
        BUS((" "))
        subgraph MEM["Memory"]
            direction LR
            ROM["ROM"] ~~~ RAM["RAM"]
        end

        BUS <---> IO
        BUS <---> MEM
    end

    MP <-- "System Bus" ---> BUS

    style TOP fill:none,stroke:none
    style BUS_COL fill:none,stroke:none
    style BUS width:1px,height:1px
```
