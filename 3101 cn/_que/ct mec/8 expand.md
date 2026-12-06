IPv6 Expansion: `2001:db8::1`

A full IPv6 address has **8 groups** of **4 hexadecimal digits** separated by colons (`:`), for 32 hex digits total.
1. **`::` represents missing zero hextets** to bring the total to 8 groups (`2001` and `db8` are 2 groups; `1` is 1 group $\rightarrow$ **5** `0000` groups fill the gap):
    - `2001:db8:0000:0000:0000:0000:0000:1`
2. **Restore leading zeros** in each hextet to 4 hex digits:
    - Expanded form: `2001:0db8:0000:0000:0000:0000:0000:0001`