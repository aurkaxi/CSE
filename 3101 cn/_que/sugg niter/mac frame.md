### IEEE 802.11 General MAC Frame

|**Field**|**Frame Control**|**Duration/ID**|**Addr 1**|**Addr 2**|**Addr 3**|**Seq Control**|**Addr 4**|**Body**|**FCS**|
|---|---|---|---|---|---|---|---|---|---|
|**Bytes**|2|2|6|6|6|2|6|0–2312|4|

- **Frame Control (2 B):** Type/subtype, `To DS`/`From DS` flags, retry, power, security.
    
- **Duration/ID (2 B):** **NAV** reservation time (µs) or AID.
    
- **Seq Control (2 B):** 12-bit sequence + 4-bit fragment number.
    
- **Body (0–2312 B):** Payload.
    
- **FCS (4 B):** 32-bit CRC.
    

### Four Address Fields (`To DS` / `From DS`)

|**To DS**|**From DS**|**Mode**|**Addr 1**|**Addr 2**|**Addr 3**|**Addr 4**|
|---|---|---|---|---|---|---|
|**0**|**0**|IBSS / Ad-hoc|DA|SA|BSSID|_None_|
|**0**|**1**|AP $\rightarrow$ STA|DA|BSSID|SA|_None_|
|**1**|**0**|STA $\rightarrow$ AP|BSSID|SA|DA|_None_|
|**1**|**1**|WDS|RA|TA|DA|SA|

- **Addr 1 (RA):** Immediate wireless receiver.
    
- **Addr 2 (TA):** Immediate wireless transmitter.
    
- **Addr 3:** Supplies missing end-to-end (**SA**/**DA**) or **BSSID** across wireless/wired hops.
    
- **Addr 4:** **SA** in WDS (`To DS=1, From DS=1`) AP-to-AP links only.
    

### 4 Addresses (Data) vs. 1 Address (CTS / ACK)

| **Aspect**        | **Data Frame**                                  | **CTS / ACK Frame**                                                                                   |
| ----------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Header / Size** | Full MAC header + body + FCS.                   | `FC (2 B)                                                                                             |
| **Addresses**     | Up to 4 (RA, TA, SA/DA/BSSID).                  | **1 only** (**RA**).                                                                                  |
| **Reason**        | Crosses APs/LANs needing hop + end-to-end MACs. | Immediate single-hop reply; copies sender's **TA** into **RA**, keeping control frames tiny and fast. |