For the given graph, determine the shortest paths from node B, and construct the least-cost path tree with forwarding table using Dijkstra’s algorithm.

![[3101 cn/Attachments/_sugg niter 2.png]]

### Graph Edges (from diagram)

- $B-A = 1$, $B-C = 4$, $B-E = 10$, $B-F = 4$
    
- $A-C = 3$, $A-D = 4$
    
- $C-D = 1$
    
- $D-E = 4$
    
- $E-F = 1$
    

### Dijkstra’s Algorithm Step-by-Step Table (Source = $B$)

- $N'$ = set of visited nodes whose least-cost path from $B$ is finalized.
    
- $D(v), p(v)$ = current least cost from $B$ to $v$, and immediate predecessor $p(v)$.
    

|**Step**|**N′**|**D(A),p(A)**|**D(C),p(C)**|**D(D),p(D)**|**D(E),p(E)**|**D(F),p(F)**|
|---|---|---|---|---|---|---|
|**0**|$\{B\}$|**$1, B$**|$4, B$|$\infty$|$10, B$|$4, B$|
|**1**|$\{B, A\}$|—|**$4, B$**|$5, A$|$10, B$|$4, B$|
|**2**|$\{B, A, C\}$|—|—|$5, A$|$10, B$|**$4, B$**|
|**3**|$\{B, A, C, F\}$|—|—|**$5, A$**|$5, F$|—|
|**4**|$\{B, A, C, F, D\}$|—|—|—|**$5, F$**|—|
|**5**|$\{B, A, C, F, D, E\}$|—|—|—|—|—|

_(Note: At Steps 1 & 2, ties between $D(C)=4$ and $D(F)=4$, and between $D(D)=5$ and $D(E)=5$, can be broken arbitrarily; both yield the exact same optimal costs.)_

### Shortest Paths from Node $B$

- **$B \rightarrow A$:** $B - A$ (Cost = **$1$**)
    
- **$B \rightarrow C$:** $B - C$ (Cost = **$4$**) _(or $B - A - C$, Cost = $4$)_
    
- **$B \rightarrow D$:** $B - A - D$ (Cost = **$5$**) _(or $B - C - D$ / $B - A - C - D$, Cost = $5$)_
    
- **$B \rightarrow F$:** $B - F$ (Cost = **$4$**)
    
- **$B \rightarrow E$:** $B - F - E$ (Cost = **$5$**)
    

### Least-Cost Path Tree (Rooted at $B$)

Plaintext

```
          (B)
        /  |  \
      1/  4|   \4
      /    |    \
    (A)   (C)   (F)
     |           |
    4|          1|
     |           |
    (D)         (E)
```

### Forwarding Table at Node $B$

|**Destination**|**Shortest Path**|**Total Cost**|**Next-Hop Link**|
|---|---|---|---|
|**A**|$B \rightarrow A$|$1$|$(B, A)$|
|**C**|$B \rightarrow C$|$4$|$(B, C)$|
|**D**|$B \rightarrow A \rightarrow D$|$5$|$(B, A)$|
|**E**|$B \rightarrow F \rightarrow E$|$5$|$(B, F)$|
|**F**|$B \rightarrow F$|$4$|$(B, F)$|