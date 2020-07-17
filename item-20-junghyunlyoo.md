자바가 제공하는 다중 구현 매커니즘은 interface, abstract class 2가지가 있다.	

두 매커니즘 모두 인스턴스 메서드를 구현할 수 있다.

(추상 클래스는 원래 제공했고, 인터페이스는 java8에 등장한 default 메소드를 이용한다)

한편 인터페이스는 추상클래스보다 여러가지 나은점이 있다. 아래에서 하나씩 살펴보자.

## 상속 혹은 구현 갯수 제한

두 매커니즘의 가장 큰 차이는 바로 이것이다.

추상클래스가 정의한 타입을 상속하는 클래스는 반드시 추상 클래스의 하위 클래스가 되어야 한다는 점이다.

자바는 단일 상속을 지원한다.

즉 추상클래스를 상속받으면 다른 클래스를 상속받을 수가 없다.

반면 인터페이스를 다수 구현하는 것은 허용된다.	

인터페이스가 선언한 메서드를 모두 정의하고 그 일반 규약을 잘 지킨 클래스라면

다른 어떤 클래스를 상속했든 또는 다른 인터페이스를 구현했든 모두 동일한 타입으로 취급할 수 있다.

## 기존 클래스에 상위 타입 지정

또한 어딘가에서 사용중인 기존 클래스에 구현, 또는 상속을 통하여 상위 타입을 지정할 때도, 이 둘은 차이점을 갖는다.

기존 사용중인 클래스에 인터페이스를 추가하는 것은 상대적으로 부담이 덜하다.

왜냐하면 implemets 구문을 추가하고 인터페이스에 정의된 메서드를 정의하면 되기 때문이다.

새로 추가만 하면 되기 때문에 기존의 코드들에 영향이 거의 없다.

동일한 인터페이스를 구현하게될 다른 클래스에도 영향이 없다.

(Comparable, Iterable, AutoCloseable 인터페이스가 위 특징을 보여주는 사례라고 볼 수 있다.)

하지만 기존 사용중인 클래스에 추상 클래스를 추가하는 것은 상대적으로 부담이 크다.

어떤 클래스에 추상 클래스를 상위 타입으로 지정하려고 할 때 추상 클래스에 서비스 로직이 자리하여 

하위 클래스가 이 로직에 대한 의존성이 생기면 이 추상 클래스를 상속할 다른 클래스에 부담이 생기게 된다.

추상 클래스의 메소드나 필드 등이 특정 자식 클래스에 최적화될 수가 있기 때문이다.

이 추상 클래스를 상속하게 될 또 다른 클래스는 특정 자식 클래스가 종속하고 있는

추상 클래스의 메소드나 필드 때문에 기능 구현에 제한이 생길 수도 있다.

혹은 필요하지 않은 부분까지 상속받아야 할 수도 있다.

## 믹스인 지원

대상 타입의 주된 기능에 선택적 기능을 혼합하는 것이 믹스인이라고 할 수 있다.	

(주 기능이 아닌 부 기능을 추가하는 기법)

인터페이스는 추상클래스와 다르게 기능을 세분화함으로써 믹스인을 쉽게 구현할 수 있다.

추상클래스는 1개씩밖에 상속할 수 없지만 인터페이스는 여러개 구현할 수 있기 때문이다.

기존 클래스에 추상 클래스를 추가하는것이 어렵기 때문에 추상 클래스로는 믹스인을 정의할 수 없다.

책임을 여러개 갖고 있는 인터페이스라면 책임을 최대한 세세하게 분리하여

해당 인터페이스 구현이 필요한 객체들이 원하는 기능의 인터페이스만 선택하여 구현하도록 한다. 

이러한 세세한 인터페이스를 믹스인 인터페이스라고 부른다.

예를 들어 Comparable은 자신을 구현한 클래스의 인스턴스들끼리는 순서를 정할 수 있다고 선언하는 믹스인 인터페이스다.

인터페이스는 믹스인 정의에 안성맞춤이다.

## 계층구조가 없는 타입 프레임워크

인터페이스로는 계층구조가 없는 타입 프레임워크를 만들 수 있다. 

타입을 계층적으로 정의하면 수많은 개념을 구조적으로 잘 표현할 수 있지만

현실에는 계층을 엄격히 구분하기 어려운 경우도 있다. 

예를 들어 가수(Singer) 인터페이스와 작곡가(SongWriter) 인터페이스가 있다고 해보자.
```java
public interface Singer {
    AudioClip sing(Song s);
}
```
```java
public interface Songwriter {
    Song compose(int chartPosition);
}
```
우리 주변엔 작곡도 하는 가수가 제법 있다. 

이 코드처럼 타입을 인터페이스로 정의하면 가수 클래스가 Singer와 Songwriter 모두를 구현해도 전혀 문제되지 않는다. 

심지어 Singer와 Songwriter 모두를 확장하고 새로운 메서드까지 추가한 제3의 인터페이스를 정의할 수도 있다. 
```java
public interface SingerSongwriter extends Singer, Songwriter {
    AudioClip strum();
    void actSensitive();
}
```
이 정도의 유연성이 항상 필요하지는 않지만 이렇게 만들어둔 인터페이스가 결정적인 도움을 줄 수도 있다. 

같은 구조를 클래스로 만들기 위해선 가능한 조합 전부를 각각의 클래스로 정의한 고도비만 계층구조가 만들어질 것이다. 

속성이 n개라면 지원해야 할 조합의 수는 2^n개나 된다. 흔히 조합 폭발이라 부르는 현상이다. 

거대한 클래스 계층구조에는 공통 기능을 정의해놓은 타입이 없으니 

자칫 매개변수 타입만 다른 메서드들을 수없이 많이 가진 거대한 클래스를 낳을 수 있다.

## 래퍼 클래스

인터페이스는 item 18에서 등장하는 래퍼 클래스 관용구에 적용되기도 한다.

이는 기능을 향상시키는 안전하고 강력한 수단이 된다.

타입을 추상 클래스로 정의해두면 그 타입에 기능을 추가하는 방법은 상속뿐이다.

상속해서 만든 클래스는 래퍼 클래스보다 활용도가 떨어지고 깨지기는 더 쉽다.

## 인터페이스의 Default 메서드
인터페이스의 메서드 중 구현 방법이 명백한 것이 있다면 그 구현을 디폴트 메서드로 제공해 프로그래머들의 일감을 덜어줄 수 있다.

item 21에서 등장하는 removeIf 메소드가 그 예이다.

```
디폴트 메서드를 제공할 때는 상속하려는 사람을 위한 설명을 @implSpec 자바독 태그를 붙여 문서화해야 한다. (item 19)
```
디폴트 메서드에도 제약은 있다.

많은 인터페이스가 equals와 hashCode, toString 같은 Object의 메서드를 정의하고 있지만 이들은 디폴트 메서드로 제공해서는 안 된다.

왜냐하면 인터페이스는 인터페이스를 구현한 객체의 상태에 접근할 수 없는데, 

equals나 hashCode, toString 메소드는 일반적으로 객체의 상태를 필수적으로 참조해야하는 경우가 많기 때문이다.

또한 인터페이스는 인스턴스 필드를 가질 수 없고 public이 아닌 정적 멤버도 가질 수 없다. (단 private 정적 메서드는 예외다)

마지막으로, 자신이 만들지 않은 인터페이스에는 디폴드 메서드를 추가할 수 없다. 

## 추상 골격 구현 클래스
한편, 인터페이스와 추상 골격 구현 클래스를 함께 제공하는 식으로 인터페이스와 추상 클래스의 장점을 모두 취하는 방법도 있다.

인터페이스로는 타입을 정의하고, 필요하면 디폴트 메서드 몇 개도 함께 제공한다.

그리고 골격 구현 클래스는 나머지 메서드들까지 구현한다.

이렇게 해두면 단순히 골격 구현을 확장하는 것만으로 이 인터페이스를 구현하는 데 필요한 일이 대부분 완료된다.

바로 템플릿 메서드 패턴이다.

```
관례상 인터페이스 이름이 Interface라면 

그 골격 구현 클래스의 이름은 AbstractInterface로 짓는다.

예를 들면, AbstractCollection, AbstractSet, AbstractList, AbstractMap 각각이 

바로 핵심 컬렉션 인터페이스의 골격 구현이다.

(SkeletalCollection, SkeletalSet, SkeletalList, SkeletalMap 형태가 더 적절했을지도 모르지만

이미 Abstract를 접두어로 쓰는 형태가 확고히 자리잡았다.)
```
골격 구현 작성은 어렵지 않다.

먼저, 인터페이스를 분석하여 다른 메서드들의 구현에 사용되는 기반 메서드들을 선정한다.

이 기반 메서드들은 추상 메서드가 된다.

그다음으로 기반 메서드들을 사용해 직접 구현할 수 있는 메서드를 모두 디폴트 메서드로 제공한다.
```
equals와 hashCode같은 Object의 메서드는 디폴트 메서드로 제공하면 안 된다는 사실을 항상 유념하자.
```
만약 인터페이스의 메서드 모두가 기반 메서드와 디폴트 메서드가 된다면 골격 구현 클래스를 별도로 만들 이유는 없다.

기반 메서드나 디폴트 메서드로 만들지 못한 메서드가 남아 있다면 

이 인터페이스를 구현하는 골격 구현 클래스를 하나 만들어 남은 메서드들을 작성해 넣는다. 

골격 구현 클래스에는 필요하면 public이 아닌 필드와 메서드를 추가해도 된다.

간단한 예로 Map.Entry 인터페이스를 살펴보자.
```java
interface Entry<K, V> {
    /**
     * Returns the key corresponding to this entry.
     *
     * @return the key corresponding to this entry
     * @throws IllegalStateException implementations may, but are not
     *         required to, throw this exception if the entry has been
     *         removed from the backing map.
     */
    K getKey();

    /**
     * Returns the value corresponding to this entry.  If the mapping
     * has been removed from the backing map (by the iterator's
     * {@code remove} operation), the results of this call are undefined.
     *
     * @return the value corresponding to this entry
     * @throws IllegalStateException implementations may, but are not
     *         required to, throw this exception if the entry has been
     *         removed from the backing map.
     */
    V getValue();

    /**
     * Replaces the value corresponding to this entry with the specified
     * value (optional operation).  (Writes through to the map.)  The
     * behavior of this call is undefined if the mapping has already been
     * removed from the map (by the iterator's {@code remove} operation).
     *
     * @param value new value to be stored in this entry
     * @return old value corresponding to the entry
     * @throws UnsupportedOperationException if the {@code put} operation
     *         is not supported by the backing map
     * @throws ClassCastException if the class of the specified value
     *         prevents it from being stored in the backing map
     * @throws NullPointerException if the backing map does not permit
     *         null values, and the specified value is null
     * @throws IllegalArgumentException if some property of this value
     *         prevents it from being stored in the backing map
     * @throws IllegalStateException implementations may, but are not
     *         required to, throw this exception if the entry has been
     *         removed from the backing map.
     */
    V setValue(V value);

    /**
     * Compares the specified object with this entry for equality.
     * Returns {@code true} if the given object is also a map entry and
     * the two entries represent the same mapping.  More formally, two
     * entries {@code e1} and {@code e2} represent the same mapping
     * if<pre>
     *     (e1.getKey()==null ?
     *      e2.getKey()==null : e1.getKey().equals(e2.getKey()))  &amp;&amp;
     *     (e1.getValue()==null ?
     *      e2.getValue()==null : e1.getValue().equals(e2.getValue()))
     * </pre>
     * This ensures that the {@code equals} method works properly across
     * different implementations of the {@code Map.Entry} interface.
     *
     * @param o object to be compared for equality with this map entry
     * @return {@code true} if the specified object is equal to this map
     *         entry
     */
    boolean equals(Object o);

    /**
     * Returns the hash code value for this map entry.  The hash code
     * of a map entry {@code e} is defined to be: <pre>
     *     (e.getKey()==null   ? 0 : e.getKey().hashCode()) ^
     *     (e.getValue()==null ? 0 : e.getValue().hashCode())
     * </pre>
     * This ensures that {@code e1.equals(e2)} implies that
     * {@code e1.hashCode()==e2.hashCode()} for any two Entries
     * {@code e1} and {@code e2}, as required by the general
     * contract of {@code Object.hashCode}.
     *
     * @return the hash code value for this map entry
     * @see Object#hashCode()
     * @see Object#equals(Object)
     * @see #equals(Object)
     */
    int hashCode();

    /**
     * Returns a comparator that compares {@link Map.Entry} in natural order on key.
     *
     * <p>The returned comparator is serializable and throws {@link
     * NullPointerException} when comparing an entry with a null key.
     *
     * @param  <K> the {@link Comparable} type of then map keys
     * @param  <V> the type of the map values
     * @return a comparator that compares {@link Map.Entry} in natural order on key.
     * @see Comparable
     * @since 1.8
     */
    public static <K extends Comparable<? super K>, V> Comparator<Map.Entry<K, V>> comparingByKey() {
        return (Comparator<Map.Entry<K, V>> & Serializable)
            (c1, c2) -> c1.getKey().compareTo(c2.getKey());
    }

    /**
     * Returns a comparator that compares {@link Map.Entry} in natural order on value.
     *
     * <p>The returned comparator is serializable and throws {@link
     * NullPointerException} when comparing an entry with null values.
     *
     * @param <K> the type of the map keys
     * @param <V> the {@link Comparable} type of the map values
     * @return a comparator that compares {@link Map.Entry} in natural order on value.
     * @see Comparable
     * @since 1.8
     */
    public static <K, V extends Comparable<? super V>> Comparator<Map.Entry<K, V>> comparingByValue() {
        return (Comparator<Map.Entry<K, V>> & Serializable)
            (c1, c2) -> c1.getValue().compareTo(c2.getValue());
    }

    /**
     * Returns a comparator that compares {@link Map.Entry} by key using the given
     * {@link Comparator}.
     *
     * <p>The returned comparator is serializable if the specified comparator
     * is also serializable.
     *
     * @param  <K> the type of the map keys
     * @param  <V> the type of the map values
     * @param  cmp the key {@link Comparator}
     * @return a comparator that compares {@link Map.Entry} by the key.
     * @since 1.8
     */
    public static <K, V> Comparator<Map.Entry<K, V>> comparingByKey(Comparator<? super K> cmp) {
        Objects.requireNonNull(cmp);
        return (Comparator<Map.Entry<K, V>> & Serializable)
            (c1, c2) -> cmp.compare(c1.getKey(), c2.getKey());
    }

    /**
     * Returns a comparator that compares {@link Map.Entry} by value using the given
     * {@link Comparator}.
     *
     * <p>The returned comparator is serializable if the specified comparator
     * is also serializable.
     *
     * @param  <K> the type of the map keys
     * @param  <V> the type of the map values
     * @param  cmp the value {@link Comparator}
     * @return a comparator that compares {@link Map.Entry} by the value.
     * @since 1.8
     */
    public static <K, V> Comparator<Map.Entry<K, V>> comparingByValue(Comparator<? super V> cmp) {
        Objects.requireNonNull(cmp);
        return (Comparator<Map.Entry<K, V>> & Serializable)
            (c1, c2) -> cmp.compare(c1.getValue(), c2.getValue());
    }
}
```
getKey, getValue는 확실히 기반 메서드이며, 선택적으로 setValue도 포함할 수 있다. 

이 인터페이스는 equals와 hashCode의 동작 방식도 정의하여 구현체에서 이 메소드들을 재정의하도록 강제했다.

아래는 Map.Entry 인터페이스를 구현한 AbstractMapEntry 추상 클래스이다.

```java
import java.util.*;

// 코드 20-2 골격 구현 클래스 (134-135쪽)
public abstract class AbstractMapEntry<K, V>
        implements Map.Entry<K, V> {
    // 변경 가능한 엔트리는 이 메서드를 반드시 재정의해야 한다.
    @Override
    public V setValue(V value) {
        throw new UnsupportedOperationException();
    }

    // Map.Entry.equals의 일반 규약을 구현한다.
    @Override
    public boolean equals(Object o) {
        if (o == this)
            return true;
        if (!(o instanceof Map.Entry))
            return false;
        Map.Entry<?, ?> e = (Map.Entry) o;
        return Objects.equals(e.getKey(), getKey())
                && Objects.equals(e.getValue(), getValue());
    }

    // Map.Entry.hashCode의 일반 규약을 구현한다.
    @Override
    public int hashCode() {
        return Objects.hashCode(getKey())
                ^ Objects.hashCode(getValue());
    }

    @Override
    public String toString() {
        return getKey() + "=" + getValue();
    }
}
```
Object 메서드들은 디폴트 메서드로 제공해서는 안 되므로 해당 메서드들은 모두 이 골격 구현 클래스에 구현한다.

toString도 기반 메서드를 사용해 구현해놨다.

골격 구현은 기본적으로 상속해서 사용하는 걸 가정하므로 item 19에서 이야기한 설계 및 문서화 지침을 모두 따라야 한다.

간략히 보여주기 위해 위 코드에서는 문서화 주석을 생략했지만 

인터페이스에 정의한 디폴트 메서드든 별도의 추상 클래스든 골격 구현은 반드시 그 동작 방식을 잘 정리해 문서로 남겨야 한다.
***
한편 단순 구현은 골격 구현의 작은 변종이라고 할 수 있다. AbstractMap.SimpleEntry가 좋은 예다.
```java
public static class SimpleEntry<K, V> implements Entry<K, V>, Serializable {
    private static final long serialVersionUID = -8499721149061103585L;
    private final K key;
    private V value;

    public SimpleEntry(K key, V value) {
        this.key = key;
        this.value = value;
    }

    public SimpleEntry(Entry<? extends K, ? extends V> entry) {
        this.key = entry.getKey();
        this.value = entry.getValue();
    }

    public K getKey() {
        return this.key;
    }

    public V getValue() {
        return this.value;
    }

    public V setValue(V value) {
        V oldValue = this.value;
        this.value = value;
        return oldValue;
    }

    public boolean equals(Object o) {
        if (!(o instanceof Entry)) {
            return false;
        } else {
            Entry<?, ?> e = (Entry)o;
            return AbstractMap.eq(this.key, e.getKey()) && AbstractMap.eq(this.value, e.getValue());
        }
    }

    public int hashCode() {
        return (this.key == null ? 0 : this.key.hashCode()) ^ (this.value == null ? 0 : this.value.hashCode());
    }

    public String toString() {
        return this.key + "=" + this.value;
    }
}
```
단순 구현도 골격 구현과 같이 상속을 위해 인터페이스를 구현한 것이지만 추상 클래스가 아니란 점이 다르다.
***
독립된 추상 클래스의 형태로든 디폴트 메서드로 이뤄진 인터페이스의 형태로든 골격 구현을 제대로 설계했다면

그 인터페이스로 나름의 구현을 만들려는 프로그래머의 일을 상당히 덜어준다.

예를 들어 다음 코드는 완벽히 동작하는 List 구현체를 반환하는 AbstractList 골격 구현이 적용된 정적 팩터리메서드이다.
```java
static List<Integer> intArrayAsList(int[] a) {
    Objects.requireNonNull(a);

    // 다이아몬드 연산자를 이렇게 사용하는 건 자바 9부터 가능하다.
    // 더 낮은 버전을 사용한다면 <Integer>로 수정하자.
    return new AbstractList<>() {
        @Override public Integer get(int i) {
            return a[i];  // 오토박싱(아이템 6)
        }

        @Override public Integer set(int i, Integer val) {
            int oldVal = a[i];
            a[i] = val;     // 오토언박싱
            return oldVal;  // 오토박싱
        }

        @Override public int size() {
            return a.length;
        }
    };
}
```
List 구현체가 여러분에게 제공하는 기능들을 생각하면

이 코드는 골격 구현의 힘을 잘 보여주는 인상적인 예라 할 수 있다.

이 예는 int 배열을 받아 Integer 인스턴스의 리스트 형태로 보여주는 어댑터이기도 하다.

```
int 값과 Integer 인스턴스 사이의 변환(박싱과 언박싱) 때문에 성능은 그리 좋지 않다.
```
또한, 이 구현에서 익명 클래스(item 24) 형태를 사용했음에 주목할 필요도 있다.

골격 구현 클래스의 아름다움은 추상 클래스처럼 구현을 도와주는 동시에

추상 클래스로 타입을 정의할 때 따라오는 심각한 제약에서는 자유롭다는 점에 있다.
***
골격 구현을 확장하는 것으로 인터페이스 구현이 거의 끝나지만 꼭 이렇게 해야 하는 것은 아니다.

구조상 골격 구현을 확장하지 못하는 처지라면 인터페이스를 직접 구현해야 한다.

이런 경우라도 인터페이스가 직접 제공하는 디폴트 메서드의 이점을 여전히 누릴 수 있다.

또한, 골격 구현 클래스를 우회적으로 이용할 수도 있다.

인터페이스를 구현한 클래스에서 해당 골격 구현을 확장한 private 내부 클래스를 정의하고

각 메서드 호출을 내부 클래스의 인스턴스에 전달하는 것이다.

item 18에서 다룬 래퍼클래스와 비슷한 이 방식을 시뮬레이트한 다중 상속이라 한다.