# [item 90] 직렬화된 인스턴스 대신 직렬화 프록시 사용을 검토하라

Serializable을 구현하는 순간 생성자 이외의 방법으로 인스턴스가 생성될 수 있다.

이로 인한 버그와 보안 문제를 줄여주는 기법이 바로 **직렬화 프록시 패턴**(serializable proxy pattern)이다.

### 직렬화 프록시 패턴

```java
class Period implements Serializable {
    private final Date start;
    private final Date end;

    public Period(Date start, Date end) {
        this.start = start;
        this.end = end;
    }

    private static class SerializationProxy implements Serializable {
        private static final long serialVersionUID = 1234567890L;
        private final Date start;
        private final Date end;

        public SerializationProxy(Period p) {
            this.start = p.start;
            this.end = p.end;
        }

        /**
         * 역직렬화시 호출
         * 오브젝트를 생성한다.
         */
        private Object readResolve() {
            return new Period(start, end); // public 생성자를 사용
        }
    }

    /**
     * 직렬화시 호출
     * 바깥 클래스의 직렬화된 인스턴스의 생성을 막는다.
     */
    private Object writeReplace() {
        return new SerializationProxy(this);
    }

    /**
     * 역직렬화시 호출
     * 직접 Period로 역직렬화하려는 불변식 훼손 시도를 막는다.
     */
    private void readObject(ObjectInputStream stream) 
						throws InvalidObjectException {
        // 
        // 
        throw new InvalidObjectException("프록시가 필요합니다.");
    }
}
```

1. 바깥 클래스의 논리적 상태를 표현하는 중첩 클래스를 설계하고, private static로 선언한다.  
→ 이 중첩 클래스가 바로 바깥 클래스의 직렬화 프록시이다.
2. 중첩 클래스의 생성자로 바깥 클래스의 매개변수를 받는다.  
→ 중첩 클래스의 생성자는 인수로 넘어온 인스턴스의 데이터를 복사한다.
3. 바깥 클래스와 중첩 클래스 모두 Serializable을 구현한다.

### 직렬화 프록시 패턴의 장점

- 생성자를 이용하지 않고 인스턴스가 생성 가능한 경우를 상당 부분 제거 가능
- 따라서, 역직렬화된 인스턴스가 해당 클래스의 불변식을 만족하는지 검사할 또 다른 수단을 강구하지 않아도 된다.
- 가짜 바이트 스트림 공격(코드88-2)과 내부 필드 탈취 공격(코드88-4)을 프록시 수준에서 차단해준다.
- 역직렬화한 인스턴스와 원래의 직렬화된 인스턴스의 **클래스**가 달라도 정상 작동한다.  
→ 실전에서 무슨 쓸모가 있나 싶겠지만, 쓸모가 있다.(?)

### 직렬화 프록시 패턴의 한계

1. 클라이언트가 멋대로 적용할 수 있는 클래스에는 적용 불가
2. 객체 그래프에 순환이 있는 클래스에도 적용 불가  
→ 이런 객체의 메서드를 readResolve 안에서 호출하려 하면 ClassCastException이 발생
3. 실행속도가 느려진다  
→ 이번 Period 예제의 경우 방어적 복사 때보다 14% 느려짐


### 직렬화 프록시 패턴을 활용한 EnumSet

- 이 클래스는 public 생성자 없이 정적 팩터리들만 제공한다
- (OpenJDK를 보면) 열거 타입의 크기에 따라 두 하위 클래스 중 하나의 인스턴스를 반환한다.  
→ 원소가 64개 이하: RegularEnumSet  
→ 원소가 64개 초과: JumboEnumSet


- 만약 원소 64개짜리 열거 타입의 EnumSet을 직렬화한 후, 원소 5개 추가해 역직렬화 하면?
    1. 처음 직렬화 될땐 RegularEnumSet 인스턴스이다.
    2. 역직렬화는 JumboEnumSet 인스턴스로 만들어진다.
- EnumSet은 직렬화 프록시 패턴을 사용해 위와 같은 동작을 가능하게 한다.

```java
// package java.util.EnumSet의 코드 일부

public abstract class EnumSet<E extends Enum<E>> extends AbstractSet<E>
    implements Cloneable, java.io.Serializable
{
    /**
     * The class of all the elements of this set.
     */
    final Class<E> elementType;

    /**
     * All of the values comprising T.  (Cached for performance.)
     */
    final Enum<?>[] universe;

    private static Enum<?>[] ZERO_LENGTH_ENUM_ARRAY = new Enum<?>[0];

    EnumSet(Class<E>elementType, Enum<?>[] universe) {
        this.elementType = elementType;
        this.universe    = universe;
    }

    public static <E extends Enum<E>> EnumSet<E> noneOf(Class<E> elementType) {
        Enum<?>[] universe = getUniverse(elementType);
        if (universe == null)
            throw new ClassCastException(elementType + " not an enum");

        if (universe.length <= 64)
            return new RegularEnumSet<>(elementType, universe);
        else
            return new JumboEnumSet<>(elementType, universe);
    }

    private static class SerializationProxy <E extends Enum<E>>
        implements java.io.Serializable
    {
        private final Class<E> elementType;

        private final Enum<?>[] elements;

        SerializationProxy(EnumSet<E> set) {
            elementType = set.elementType;
            elements = set.toArray(ZERO_LENGTH_ENUM_ARRAY);
        }

        // instead of cast to E, we should perhaps use elementType.cast()
        // to avoid injection of forged stream, but it will slow the implementation
        @SuppressWarnings("unchecked")
        private Object readResolve() {
            EnumSet<E> result = EnumSet.noneOf(elementType);
            for (Enum<?> e : elements)
                result.add((E)e);
            return result;
        }

        private static final long serialVersionUID = 362491234563181265L;
    }
}
```
