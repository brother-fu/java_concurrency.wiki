> 1. Collections.synchronizedXxx (OK, but not good enough)
  - 实现方式是confinement, 然后给被包裹的class加synchronization
  - compound action `多个atomic action构成一个semantic` (iteration / navigation / put-if-absent) 就不行了

-----
|  java 中一个thread在iterate的时候，`另一个`**thread**不能进行concurrent modification, java 会用一个internal 的state来check epoch.

-----
> 2. Concurrent Collections (仅仅1的话，performance suffer，design class for multiple thread access)

- **尽量不要用Collections.synchronizedXxx**
  - Queue -> BlockingQueue (like ConcurrentLinkedQueue)  `insert / retrieval 会用block`
  - Map -> ConcurrentHashMap
  - List -> CopyOnWriteArrayList
- **Client side locking 不起作用了，like ConcurrentHashMap can not be used for exclusive access**
- **只好自带一些compound action 了**

### blockingqueue 以及producer & consumer pattern
