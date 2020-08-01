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

```java
// 컴파일은 되지만 경고가 두개 발생한다. 
Union.java:5: warning: [unchecked] unchecked call to HashSet(Collection<? extends E> as a member of raw type HashSet
Set result = new HashSet(s1);
              *에러발생*

Union.java:6: warning: [unchecked] unchecked call to addAll(Collection<? extends E> as a member of raw type Set
result.addAll(s2);

```
> 경고를 없애려면 이 메서드를 타입 안전하게 만들어야 한다. 메서드 선언에서의 세 집합(입력 2개, 반환 1개)의 원소 타입을 타입 매개변수로 명시

> 메서드 안에서도 이 타입 매개변수만 사용하게 수정하면 된다. (타입 매개변수들을 선언하는) 타입 매개변수 목록은 메서드의 제한자와 반환 타입 사이에 온다. 

* 다음 코드에서 타입 매개변수 목록은 메서드의 제한자와 반환 타입 사이에 온다. 
* 다음 코드에서 타입 매개변수 목록은 <E> 이고 반환 타입은 Set<E>이다. 
* 타입 매개 변수의 명명 규칙은 제네릭 메서드나 제네릭 타입이나 똑같다. (아이템 29, 68) 

```java
// 제네릭 메서드 
public static <E> Set<E> union(Set<E> s1, Set<E> s2) {
    Set<E> result = new HashSet<>(s1);
    result.addAll(s2);
    return result;
}
```
* 단순한 제네릭 메서드라면 충분하다
* 이 메서드는 경고 없이 컴파일되며 타입 안전하고 쓰기도 쉽다. 
***
