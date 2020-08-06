## 이왕이면 제네릭 메서드로 만들라

* 클래스와 마찬가지로 메서드도 제네릭으로 만들 수 있다. 

* 매개변수화 타입을 받는 *정적 유틸리티 메서드*는 보통 제네릭이다. 

https://stackoverrun.com/ko/q/12305035

- [x] Collections의 알고리즘 메서드(binarySearch, sort 등)는 모두 제네릭이다. 

* 로 타입 사용 - 안티패턴

```java
public static Set union(Set s1, Set s2) {
	Set result = new HashSet(s1);
    result.addAll(s2);
    return result;
}
```

컴파일은 되지만 경고가 발생한다.

경고를 없애기 위해서는 이 메서드를 type safe하게 만들어야 한다. 제네릭을 통해 type safe하게만들어 보자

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

** 제네릭 메서드를 활용하는 간단한 프로그램
```java
public static void main(String[] args) {
   Set<String> guys = Set.of("톰", "딕", "혜리");
   Set<String> guys = Set.of("래리", "모에", "컬리");
   Set<String> aflCio = union(guys, stooges);
   System.out.println(aflCio);

}

```

* 이 프로그램을 실행하면 "[모에, 톰, 해리, 래리, 컬리, 딕]" 이 출력된다. (원소 순서는 구현 방식에 따라서 달라진다.)
* union 메서드는 집합 3개 (입력 2개, 반환 1개)의 타입이 모두 같아야 한다. 이를 한정적 와일드카드 타입(아이템 31)을 사용하여 더 유연하게 개선할 수 있다. 
* 때때로 불변 객체를 여러 타입으로 활용할 수 있게 만들어야 할 때가 있다.
* 제네릭은 런타임에 타입 정보가 소거(아이템 28)되므로 하나의 객체를 어떤 타입으로든 매개변수화할 수 있다.
* 