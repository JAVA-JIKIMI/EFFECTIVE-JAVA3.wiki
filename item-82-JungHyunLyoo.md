## 멀티스레드 관련 API 문서화의 중요성

어떤 메서드가 멀티스레드 환경에서 어떻게 동작할 지 API 문서에 기록해놓는 것은 매우 중요하다. 

기록해놓지 않으면 클라이언트는 **동기화 된 경우와 그렇지 않은 경우 2가지 중 하나를 

가정해서 코딩**해야하고, 이는 **심각한 오류**로 이어질 수 있다. (item78, item79)

## API 문서 내의 synchronized만으로는 안심할 수 없다

메서드 선언에 synchronized 한정자를 선언하는 것은 구현 이슈일 뿐 API에 

영향을 주지 않는다. 따라서 API 문서 내 메서드에 synchronized 한정자가 붙었을 지라도 

스레드 안전을 100% 보장할 순 없다. 멀티스레드 환경에서도 API를 스레드 안전하게 사용하려면

클래스가 지원하는 스레드 안정성 수준을 API 문서에 정확히 명시해야 한다. 

다음은 스레드 안전성 수준의 단계이다

1. **불변(immutable)**

이 클래스의 인스턴스는 마치 상수와 같아서 외부 동기화도 필요없다
(String, Long, BigInteger(item7))

2. **무조건적 스레드 안전(unconditionally thread-safe)**

이 클래스의 인스턴스는 수정될 수 있다.

하지만 내부에서 충실히 동기화되어있다. (AtomicLong, ConcurrentHashMap)

```java
//AtomicLong.incrementAndGet
public final long incrementAndGet() {
    return unsafe.getAndAddLong(this, valueOffset, 1L) + 1L;
}
//unsafe.getAndAddLong
public final long getAndAddLong(Object var1, long var2, long var4) {
    long var6;
    do {
        var6 = this.getLongVolatile(var1, var2);
    } while(!this.compareAndSwapLong(var1, var2, var6, var6 + var4));

    return var6;
}
```
```java
//ConcurrentHashMap.putVal
final V putVal(K key, V value, boolean onlyIfAbsent) {
    if (key == null || value == null) throw new NullPointerException();
    int hash = spread(key.hashCode());
    int binCount = 0;
    for (Node<K,V>[] tab = table;;) {
        Node<K,V> f; int n, i, fh;
        if (tab == null || (n = tab.length) == 0)
            tab = initTable();
        else if ((f = tabAt(tab, i = (n - 1) & hash)) == null) {
            if (casTabAt(tab, i, null,
                    new Node<K,V>(hash, key, value, null)))
                break;                   // no lock when adding to empty bin
        }
        else if ((fh = f.hash) == MOVED)
            tab = helpTransfer(tab, f);
        else {
            V oldVal = null;
            synchronized (f) {
                if (tabAt(tab, i) == f) {
                    if (fh >= 0) {
                        binCount = 1;
                        for (Node<K,V> e = f;; ++binCount) {
                            K ek;
                            if (e.hash == hash &&
                                    ((ek = e.key) == key ||
                                            (ek != null && key.equals(ek)))) {
                                oldVal = e.val;
                                if (!onlyIfAbsent)
                                    e.val = value;
                                break;
                            }
                            Node<K,V> pred = e;
                            if ((e = e.next) == null) {
                                pred.next = new Node<K,V>(hash, key,
                                        value, null);
                                break;
                            }
                        }
                    }
                    else if (f instanceof TreeBin) {
                        Node<K,V> p;
                        binCount = 2;
                        if ((p = ((TreeBin<K,V>)f).putTreeVal(hash, key,
                                value)) != null) {
                            oldVal = p.val;
                            if (!onlyIfAbsent)
                                p.val = value;
                        }
                    }
                }
            }
            if (binCount != 0) {
                if (binCount >= TREEIFY_THRESHOLD)
                    treeifyBin(tab, i);
                if (oldVal != null)
                    return oldVal;
                break;
            }
        }
    }
    addCount(1L, binCount);
    return null;
}
```

3. **조건부 스레드 안전(conditionally thread-safe)**

'무조건적 스레드 안전'과 같으나, 일부 메서드는 동시에 사용하려면 외부 동기화가 필요하다.

Collections.synchronized 래퍼 클래스가 반환한 컬렉션들의 반복자들이 이에 해당한다

```java
public class Collections {
    static class SynchronizedList<E>
            extends java.util.Collections.SynchronizedCollection<E>
            implements List<E> {

        public ListIterator<E> listIterator() {
            return list.listIterator(); // Must be manually synched by user
        }
    }
}
```

4. **스레드 안전하지 않음**

이 클래스의 인스턴스는 수정될 수 있다.

메서드 호출을 클라이언트가 선택한 외부 동기화 매커니즘으로 감싸야 한다 (ArrayList, HashMap)

5. **스레드 적대적**

이 클래스는 모든 메서드 호출을 외부 동기화로 감싸더라도 멀티스레드 환경에서 안전하지 않다.

이 수준의 클래스는 일반적으로 정적 데이터를 아무 동기화 없이 수정한다.

보통 고의로 만들어지지는 않고 우연히 만들어지는 경우가 많다.

이 클래스들은 수정되어 재배포되거나 deprecated API로 지정된다 (item78)

## 조건부 스레드 안전한 클래스를 API 문서화할 때 주의할 점

어떤 순서로 호출할 때 외부 동기화가 필요한지, 그리고 그 순서로 호출하려면 

어떤 락 혹은 락들을 얻어야 하는지 알려줘야 한다. 일반적으로 인스턴스 자체를 

락으로 얻지만 예외도 있다. Collections.synchronizedMap의 API 문서에는 다음과 같이 써 있다.

```java
/**
 * Returns a synchronized (thread-safe) map backed by the specified
 * map.  In order to guarantee serial access, it is critical that
 * <strong>all</strong> access to the backing map is accomplished
 * through the returned map.<p>
 *
 * It is imperative that the user manually synchronize on the returned
 * map when iterating over any of its collection views:
 * <pre>
 *  Map m = Collections.synchronizedMap(new HashMap());
 *      ...
 *  Set s = m.keySet();  // Needn't be in synchronized block
 *      ...
 *  synchronized (m) {  // Synchronizing on m, not s!
 *      Iterator i = s.iterator(); // Must be in synchronized block
 *      while (i.hasNext())
 *          foo(i.next());
 *  }
 * </pre>
 * Failure to follow this advice may result in non-deterministic behavior.
 *
 * <p>The returned map will be serializable if the specified map is
 * serializable.
 *
 * @param <K> the class of the map keys
 * @param <V> the class of the map values
 * @param  m the map to be "wrapped" in a synchronized map.
 * @return a synchronized view of the specified map.
 */
public static <K,V> Map<K,V> synchronizedMap(Map<K,V> m) {
    return new SynchronizedMap<>(m);
}
```
클래스의 스레드 안전성은 보통 클래스의 문서화 주석에 기재하지만, 독특한 특성의 메서드라면 

해당 메서드의 주석에 기재하도록 하자.

또한 반환 타입만으로는 명확히 알 수 없는 정적 팩터리라면 자신이 반환하는 객체의 

스레드 안전성을 반드시 문서화해야 한다. 

앞서의 Collectsions.synchronizedMap이 좋은 예다.

## 비공개 락 객체 관용구

클래스가 외부에서 사용할 수 있는 락을 제공하면 클라이언트에서 일련의 메서드 호출을 

원자적으로 수행할 수 있다. 하지만 이 유연성에는 대가가 따른다. 

내부에서 처리하는 고성능 동시성 제어 메커니즘과 혼용할 수 없게 된다. 

그래서 ConcurrentHashMap같은 동시성 컬렉션과는 함께 사용하지 못한다.

또한, 클라이언트가 공개된 락을 오래 쥐고 놓지 않는 

서비스 거부 공격(denial-of-service attack)을 수행할 수도 있다.

이 서비스 거부 공격을 막으려면 synchronized 메서드 대신 비공개 락 객체를 사용해야 한다.

```java
//final을 통해 락 객체의 교체 방지
private final Object lock = new Object();

public void foo() {
    synchronized (lock) {

    }
}
```
비공개 락 객체는 클래스 바깥에선 볼수 없으니, 클라이언트가 그 객체의 동기화에 관여할 수 없다. 

(item15의 조언을 따라 락 객체를 동기화 대상 객체 안으로 캡슐화한 것이다.)

비공개 락 객체 관용구는 무조건적 스레드 안전 클래스에서만 사용할 수 있다.

조건부 스레드 안전 클래스에서는 특정 호출 순서에 필요한 락이 무엇인지를 클라이언트에게 

알려줘야 하므로 이 관용구를 사용할 수 없다.