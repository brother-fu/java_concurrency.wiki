## 原理 (分析thread-safety/构建thread-safety class)：
 - 这个class有哪些invariant.
 - 这些invariant之间有什么extra restriction.   
   - **compound action** 很可能因此会有额外的限定
 - Internal state `没有publish`，或者`safe publish` 出去；

### 什么是safe publish:
> 两个步骤：
> 1. 自己construct好了才publish (reference 和 internal state 同时被看到)
> 2. publish 之后做了任何改动其它thread 也能马上看到(volatile / lock)

- immutable class 满足1就行 （没有internal state）
- effective immutable class safe publish
  - static initializer: `public static Holder hold = new Holder(42)`  1 yes 2 ?
  - volatile / AtomicReference   1&&2
  - final   1&&2
  - properly guarded by a lock   1&&2
- publish 出去的只是**copy**    1&&2


------
## 技术角度 (构建thread-safety)：

1.  confinement(不publish）
 - thread/stack confinement: (只有一个thread能访问到，不需要额外干什么)
 - class confinement: 把不是thread-safe的东西放到一个新的class里面，然后用synchronization来感化它, 会比把instance 直接放在一个所有人都能access的地方更容易分析thread-safety, **注意object没有被publish**, e.g
```java
@ThreadSafe
public class ThreadSafeList {
 List<Integer> list = new ArrayList<Integer>(3);
 public synchronized void addInteger(int i) {
   list.add(i);
  }
 public synchronized boolean containsPerson(Integer p) {
   return list.contains(p);
 }
}
```
或者
```java
Collections.synchronized(new ArrayList<E>()); 
```
-------
2. delegate 到底下thread-safe的state，如果state是thread-safe的话，会更好分析；
 - 注意state的ownship, 如果底下的thread-safe的class是一个container, publish的时候需要copy / 用immutable class
 - **如果底下的state还有额外的invariant的情况的话**，可能需要额外加一把锁，**但是要注意用的是同一把锁**
   - 方式1:  直接在原来class里面加method, 保证用的是同一把锁
   - 方式2:  composite, `Collections.synchronized()`系列能做到这个
```java
@ThreadSafe
public class ThreadSafeList {
  private List<Integer> list = Collections.synchronized(new ArrayList()); // synchronize 用的是list的锁
  public boolean putIfAbsent(Integer x) {
    synchronzied (list) {
      xxx;
    }
  }
}
```


