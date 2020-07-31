## 이왕이면 제네릭 메서드로 만들라

* 클래스와 마찬가지로 메서드도 제네릭으로 만들 수 있다. 

* 매개변수화 타입을 받는 정적 유틸리티 메서드는 보통 제네릭이다. 

> Collections의 알고리즘 메서드(binarySearch, sort 등)는 모두 제네릭이다. 

* raw type을 수용불가 (Set, List)

```java
public static <E> Set<E> union(Set<E> s1, Set<E> s2) {
    Set<E> result = new HashSet<>(s1);
    result.addAll(s2);
    return result;
}
```
