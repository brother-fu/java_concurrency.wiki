1. 从原理上来分析
 - 这个class有哪些invariant.
 - 这些invariant之间有什么extra restriction.
 - 这些internal state 没有publish出去，或者publish 出去也合理地同步了；


2. 从实现的技术细节来分析(可以根据实现方式，分析能够稍微快一点)
- confinement: 把不是thread-safe的东西放到一个新的class里面，然后用synchronization来感化它
- 


