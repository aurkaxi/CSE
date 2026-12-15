There are 2 memory models supported in the Pentium architecture. (Actually it is the 486 and more recent models that support 2 models.)

In both models, memory is accessed using an address. It is the way that addresses are formed (within the processor) that differs in the 2 models.

### Flat Memory Model
* The memory model that we use, and the memory model that every other manufacturer's processors also use.

### Segmented Memory Model
* Different parts of a program are assumed to be in their own, set-aside portions of memory. These portions are called segments.
* An address is formed from 2 pieces: a segment location and an offset within a segment. Each of these pieces can be shorter (contain fewer bits) than a whole address. This is much of the reason that Intel chose this form of memory model for its earliest single-chip processors.
* There are segments for:
  * code
  * data
  * stack
  * other
* Which segment something is in can be implied by the memory access involved. An instruction fetch will always be looking in the code segment. A `push` instruction always accesses the stack segment.

---

### Navigation
* [[pentium]]
* [[pentium registers]]
* [[pentium addressing modes]]
