1. Consider the network below, starting at t = 10 s with synchronized clocks. Complete node A’s forwarding tables at 15 s, 25 s, and 35 s using distance-vector routing

![[3101 cn/Attachments/Pasted image 20261202220104.png]]

## **Distance Vector Routing – Node A**

**Given:** All nodes start at \(t=10s\) with synchronized clocks.

We use the Bellman-Ford distance vector equation:

\[ D_x(y)=\min_{v}\{c(x,v)+D_v(y)\} \]

Node A initially knows only the costs to its directly connected neighbors.

### **1. Initial Routing Table at** \(t=10s\)

|Destination|Next Hop|Cost|
|---|---|---|
|A|–|0|
|B|B|5|
|C|C|20|
|D|D|30|
|E|–|∞|
|F|–|∞|

### **2. Forwarding Table at** \(t=15s\)

After the first distance-vector exchange:

|Destination|Next Hop|Cost|
|---|---|---|
|A|–|0|
|B|B|5|
|C|B|10|
|D|C|25|
|E|D|32|
|F|D|40|

### **3. Forwarding Table at** \(t=25s\)

After the second exchange:

|Destination|Next Hop|Cost|
|---|---|---|
|A|–|0|
|B|B|5|
|C|B|10|
|D|B|15|
|E|C|27|
|F|C|35|

### **4. Forwarding Table at** \(t=35s\)

After the third exchange:

|Destination|Next Hop|Cost|
|---|---|---|
|A|–|0|
|B|B|5|
|C|B|10|
|D|B|15|
|E|B|17|
|F|B|25|

### **5. Summary**

|Destination|At 15s|At 25s|At 35s|
|---|---|---|---|
|A|0|0|0|
|B|5|5|5|
|C|10|10|10|
|D|25|15|15|
|E|32|27|17|
|F|40|35|25|

**Conclusion:** With each exchange, node A learns better routes through its neighbors. The table has not fully converged at 35 seconds; the final shortest costs to E and F are 17 and 22, respectively.

_Assumption: The first exchange occurs at 15s, followed by exchanges every 10 seconds. Each exchange uses the previous round's distance vectors._