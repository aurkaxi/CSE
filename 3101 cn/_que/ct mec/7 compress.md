Given IPv6 address:
`2001:0db8:0000:0001:0000:0000:0000:0010`

Step 1: Remove leading zeros from each group.
`2001:db8:0:1:0:0:0:10`

Step 2: Replace the longest consecutive sequence of zero groups with `::`**.**
There are three consecutive zero groups.
Final Compressed IPv6 Address
`2001:db8:0:1::10`