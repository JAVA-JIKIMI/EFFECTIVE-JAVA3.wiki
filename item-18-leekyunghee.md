## 상속보다는 컴포지션을 사용하라.  
* 코드 재사용의 강력한 수단
* 상위 클래스와 하위 클래스를 모두 같은 프로그래머가 통제하는 패키지 안에서라면 상속도 안전한 방법 
* 확장할 목적으로 설계되었고 문서화도 잘 된 클래스도 안전하다. 

> 메서드 호출과 달리 상속은 캡슐화를 깨뜨린다. 
- 상위 클래스에 따라 하위 클래스의 동작에 이상이 생길 수 있다. 

```java 
// 상속의 잘못된 사용 
public class InstrumentedHashSet<E> extends HashSet<E> {
    // 추가된 원소의 수
    private int addCount = 0;

    public InstrumentedHashSet() {
    }

    public InstrumentedHashSet(int initCap, float loadFactor) {
        super(initCap, loadFactor);
    }

    @Override public boolean add(E e) {
        addCount++;
        return super.add(e);
    }

    @Override public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }

    public int getAddCount() {
        return addCount;
    }

    // addAll 메서드로 원소 3개를 더했을 경우 
    public static void main(String[] args) {
        InstrumentedHashSet<String> s = new InstrumentedHashSet<>();
        s.addAll(List.of("틱", "탁탁", "펑"));    // Arrays.asList 
        System.out.println(s.getAddCount());    // 3을 반환할 것으로 예상하나 6을 반환 
    }
}
// HashSet의 addAll 메서드가 add 메서드를 사용해 구현된 데 있다. 
// InstrumentedHashSet의 addAll은 addCount에 3을 더한 후 HashSet의 addAll 구현을 호출
// 하위 클래스에서 addAll 메서드를 재정의 하지 않으면 문제를 고칠 수 있다. 
```

### 기본 클래스를 확장하는 대신 새로운 클래스를 만들고 private 필드로 기존 클래스의 인스턴스를 참조하게 하자. 
### 기존 클래스가 새로운 클래스의 구성요소로 쓰인다는 설계 - composition 
> 새 클래스의 인스턴스 메서드들은 (private 필드로 참조하는) 기존 클래스의 대응하는 메서드를 호출해 그 결과를 반환한다. (aka 전달)

> 새 클래스의 메서드들을 전달 메서드라고 한다. 


```java
//Wrapper class 상속 대신 컴포지션을 사용
public class InstrumentedSet<E> extends ForwardingSet<E> {
    private int addCount = 0;

    public InstrumentedSet(Set<E> s) {
        super(s);
    }

    @Override public boolean add(E e) {
        addCount++;
        return super.add(e);
    }
    @Override public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }
    public int getAddCount() {
        return addCount;
    }

    public static void main(String[] args) {
        InstrumentedSet<String> s = new InstrumentedSet<>(new HashSet<>());
        s.addAll(List.of("틱", "탁탁", "펑"));
        System.out.println(s.getAddCount());
    }
}
```


```java
// 재사용할 수 있는 전달 클래스 
public class ForwardingSet<E> implements Set<E> {
    private final Set<E> s;
    public ForwardingSet(Set<E> s) { this.s = s; }

    public void clear()               { s.clear();            }
    public boolean contains(Object o) { return s.contains(o); }
    public boolean isEmpty()          { return s.isEmpty();   }
    public int size()                 { return s.size();      }
    public Iterator<E> iterator()     { return s.iterator();  }
    public boolean add(E e)           { return s.add(e);      }
    public boolean remove(Object o)   { return s.remove(o);   }
    public boolean containsAll(Collection<?> c)
                                   { return s.containsAll(c); }
    public boolean addAll(Collection<? extends E> c)
                                   { return s.addAll(c);      }
    public boolean removeAll(Collection<?> c)
                                   { return s.removeAll(c);   }
    public boolean retainAll(Collection<?> c)
                                   { return s.retainAll(c);   }
    public Object[] toArray()          { return s.toArray();  }
    public <T> T[] toArray(T[] a)      { return s.toArray(a); }
    @Override public boolean equals(Object o)
                                       { return s.equals(o);  }
    @Override public int hashCode()    { return s.hashCode(); }
    @Override public String toString() { return s.toString(); }
}

// 다른 Set에 계층 기능을 덧씌운다는 뜻에서 Decorator 패턴임 
// 래퍼 객체가 내부 객체에 자기 자신의 참조를 넘기는 경우만 위임에 해당한다. 
```


* 패키지 바깥에서 접근할 수 있는 클래스라면 접근자를 제공하므로써 클래스 내부의 표현 방식을 언제든지 바꿀 수 있음
* public 클래스가 필드를 공개하면 이를 사용하는 클라이언트가 생겨날 것이므로 내부 표현 방식을 마음대로 바꿀 수 없게 된다. 

> package-private 클래스 혹은 private 중첩 클래스라면 데이터 필드를 노출한다 해도 하당의 문제가 없다. 

### public 클래스의 필드를 직접 노출하지 말라는 규칙을 어긴 사례 
* java.awt.package 
> Point, Dimension class (item 67)

### 인스턴스 필드 불변일 경우 단점 
* public 클래스의 필드가 불변이라면 직접 노출할 때의 단점이 조금은 줄어 들지만 API를 변경하지 않고는 표현 방식을 바꿀 수 없음
* 필드를 읽을 때 부수 작업을 수행할 수 없다.


> 핵심 정리 
```
클래스 B가 클래스 A와 is-a 관계일 때만 클래스 A를 상속해야 한다. 

- A는 B 중 하나
- A는 B를 상속함
- A는 B의 서브클래스
- A는 B의 속성을 모두 계승함

상속은 강력하지만 캡슐화를 해친다는 문제 

상위 클래스가 확장을 고려해 설계되지 않았다면 is-a 관계일 때도 문제가 될 수 있음

* 상속의 취약점을 피하려면 상속 대신 컴포지션과 전달을 사용하자. 

```
