## 표준 함수형 인터페이스의 등장
자바가 람다를 지원하면서, 템플릿 메서드 패턴의 매력이 줄고 함수 객체를 받는 정적 팩터리나 생성자를 제공하는 방식이 주목(?)을 받고 있다.

LinkedHashMap의 removeEldestEntry을 예를 들어보자.

```java
protected boolean removeEldestEntry(Map.Entry<K,V> eldest) {
        return false;
}
```

```java
void afterNodeInsertion(boolean evict) { // possibly remove eldest
        LinkedHashMap.Entry<K,V> first;
        if (evict && (first = head) != null && removeEldestEntry(first)) {
            K key = first.key;
            removeNode(hash(key), key, null, false, true);
        }
}
```

위 메서드를 재정의하면 캐시로 사용할 수가 있다.

LinkedHashMap을 오늘날 다시 구현한다면 함수 객체를 받는 정적 팩터리나 생성자를 제공했을 것이다.
```java
@FunctionalInterface interface EldestEntryRemovalFunction<K,V> {
        boolean remove(Map<K,V> map, Map.Entry<K,V> eldest); 
}
```

## 표준 함수형 인터페이스

이렇게 인터페이스를 직접 만들어서 사용할 수도 있지만, java.util.function 패키지 안에 다양한 함수형 인터페이스가

정의되어 있기 때문에 이 표준 함수형 인터페이스를 적극 활용하는 것이 효율적이다.

표준 함수형 인터페이스는 유용한 디폴트 메서드들도 많이 제공한다는 장점도 있다.

## 표준 함수형 인터페이스의 종류

java.util.function 패키지엔 총 43개의 인터페이스가 있지만, 이 중 6개의 기본 형태의 인터페이스만 기억하면

나머지 인터페이스들을 유추해낼 수 있다.

* **UnaryOperator<T>** / **T apply(T t)** / **String::toLowerCase**
* **BinaryOperator<T>** / **T apply(T t1, T t2)** / **BigInteger::add**
* **Predicate<T>** / **boolean test(T t)** / **Collection::isEmpty**
* **Function<T,R>** / **R apply(T t)** / **Arrays.asList**
* **Supplier<T>** / **T get()** / **Instant:now**
* **Consumer<T>** / **void accept(T t)** / **System.out::println**

이 기본 인터페이스들은 기본 타입인 int, long, double용으로 각 3개씩 변형이 생겨난다.

**IntPredicate** / **LongPredicate** / **DoublePredicate**

또한 Function 인터페이스는 기본 타입을 반환하는 변형이 총 9개가 더 있다.

**IntToDoubleFunction** / **IntToLongFunction** / **IntUnaryOperator**(인수와 같은 타입을 반환)

그리고 기본 함수형 인터페이스 중 아래 3개에는 인수를 2개씩 받는 변형 인터페이스가 있다.

**BiPredicate<T, U>** / **BiFunction<T, U, R>** / **BiConsumer<T, U>**

BiFunction<T, U, R>에는 다시 기본 타입을 반환하는 세 변형 

**ToIntBiFunction<T, U>** / **ToLongBiFunction<T, U>** / **ToDoubleFunction<T>** 이 있다.

Consumer에도 객체 참조와 기본 타입 하나, 즉 인수를 2개 받는 변형인 

**ObjDoubleConsumer<T>** / **ObjIntConsumer<T>** / **ObjLongConsumer<T>** 가 존재 한다.

마지막으로 **BooleanSupplier** 인터페이스는 boolean을 반환하도록 한 Supplier의 변형이다.