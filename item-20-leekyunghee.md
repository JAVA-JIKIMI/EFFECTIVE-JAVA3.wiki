## 추상 클래스 보다는 인터페이스를 우선하라 
* 추상 클래스가 정의한 타입을 구현하는 클래스는 반드시 추상 클래스의 하위 클래스가 되어야 한다. 
* 인터페이스가 선언한 메서드를 모두 정의하고 일반 규칙을 잘 지킨 클래스라면 다른 어떤 클래스를 상속했든 같은 타입으로 취급된다. 
* 기존 클래스에도 손쉽게 새로운 인터페이스를 구현해 넣을 수 있다. 
> 두 클래스가 같은 추상 클래스를 확장하길 원한다면 그 추상 클래스는 계층구조상 두 클래스의 공통 조상이어야 한다. 
> 이 방식은 클래스 계층 구조에 커다란 혼란을 일으킨다.

### 인터페이스는 믹스인(mixin) 정의에 안성맞춤이다. 

### 믹스인이란 클래스가 구현할 수 있는 타입으로 믹스인을 구현한 클래스에 원래의 **주된 타입** 외에도 특정 선택적 행위를 제공한다고 선언하는 효과를 준다. 
> Comparable은 자신을 구현한 클래스의 인스턴스들 끼리는 순서를 정할 수 있다고 선언하는 믹스인 인터페이스 이다.

> 대상 타입의 주된 기능에 선택적 기능을 혼합한다고 해서 믹스인이라고 부른다. 

> 인터페이스로는 계층구조가 없는 타입 프레임워크를 만들 수 있다. 

### 고도 비만 계층 구조 
- 모든 조합 

- 조합 폭발 
 
```java
// 골격 구현을 클래스 
public abstract class AbstractMapEntry<K,V>
        implements Map.Entry<K,V> {
    // 변경 가능한 엔트리는 이 메서드를 반드시 재정의해야 한다.
    @Override public V setValue(V value) {
        throw new UnsupportedOperationException();
    }
    
    // Map.Entry.equals의 일반 규약을 구현한다.
    @Override public boolean equals(Object o) {
        if (o == this)
            return true;
        if (!(o instanceof Map.Entry))
            return false;
        Map.Entry<?,?> e = (Map.Entry) o;
        return Objects.equals(e.getKey(),   getKey())
                && Objects.equals(e.getValue(), getValue());
    }

    // Map.Entry.hashCode의 일반 규약을 구현한다.
    @Override public int hashCode() {
        return Objects.hashCode(getKey())
                ^ Objects.hashCode(getValue());
    }

    @Override public String toString() {
        return getKey() + "=" + getValue();
    }
}

// 단순 구현은 골격 구현의 작은 변종으로 Abstract Map.SimpleEntry가 좋은 예다. 
// 단순 구현도 골격 구현과 같이 상속을 위해 인터페이스를 구현한 것이지만 추상 클래스가 아니란 점이 다르다. 
```

> 핵심 정리 
```
골격 구현을 함께 제공하자. 
가능한 한 인터페이스의 디폴트 메서드로 제공하여 그 인터페이스를 구현한 모든 곳에서 활용하도록 하는 것이 좋다. 
```
