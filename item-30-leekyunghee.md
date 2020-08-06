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

### 제네릭 메서드를 활용하는 간단한 프로그램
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
> 하지만 이렇게 하려면 요청한 타입 매개 변수에 맞게 매번 그 객체의 타입을 바꿔주는 정적 팩터리를 만들어야 한다. 
- [x] 이 패턴을 제네릭 싱글턴 팩터리라 하며 Collections.reverseOrder 같은 함수 객체(아이템 42)나 Collections.emptySet 같은 컬렉션용으로 사용한다.

### 항등 함수를 담은 클래스를 만들자.
* 자바 라이브러리의 Function.identity를 사용하면 된다.(아이템 59)
* 항등함수 객체는 상태가 없으니 요청할 때마다 새로 생성하는 것은 낭비다. 
* 자바의 제네릭이 실체화된다면 항등함수를 타입별로 하나씩 만들어야 했겠지만 소거 방식을 사용한 덕에 제네릭 싱글턴 하나면 충분하다. 

```java
private static UnaryOperator<Object> IDENTITY_FN = (t) -> t;

@SuppressWarnings("unchecked")
public static <T> UnaryOPerator<T> identityFunction() {
    return (UnaryOperator<T>) INDENTITY_FN;
}
```
* INDENTITY_FN을 UnaryOperator<T>로 형변환하면 비검사 형변환 경고가 발생한다. 
* T가 어떤 타입이든 UnaryOperator<Object>는 UnaryOperator<T>가 아니기 때문이다. 
* 항등함수란 입력값을 수정 없이 그대로 반환하는 특별한 함수이므로 T가 어떤 타입이든 UnaryOperator<T>를 사용해도 타입 안전하다. 

### 재귀적 타입 한정
* 주로 타입의 자연적 순서를 정하는 Comparable 인터페이스(아이템 14)와 함께 씅쓰인다.
```java
public interface Comparable<T> {
   int compareTo(T o);
} 
```
- [x] 여기서 타입 매개변수 T는 Comparable<T>를 구현한 타입이 비교할 수 있는 원소의 타입을 정의한다. 
* 실제로 거의 모든 타입은 자신과 같은 타입의 원소와만 비교할 수 있다.
* 따라서 String은 Comparable<String>을 구현하고 Integer는 Comparable<Integer>를 구현하는 식이다. 

> Comparable을 구현한 원소의 컬렉션을 입력받는 메서드들은 주로 그 원소들을 정렬 혹은 검색하거나 최솟값이나 최댓값을 구하는 식으로 사용된다. 

> 이 기능을 수행하려면 컬렉션에 담긴 모든 원소가 상호 비교될 수 있어야 한다. 

### 타입 한정인 <E extends Comparable<E>>는 "모든 타입 E는 자신과 비교할 수 있다"라고 읽을 수 있다. 
#### 상호 비교 가능하다는 뜻을 아주 정확하게 표현했다고 할 수 있다. 

```java
// 컬렉션에 담긴 원소의 자연적 순서를 기준으로 최댓값을 계산하며 컴파일 오류나 경고는 발생하지 않는다. 
public static <E extends Comparable<E>> E max(Collection<E> c) {
   if(c.isEmpty()) 
        throw new IllegalArgumentException("컬렉션이 비어 있습니다.");
   E result = null;
   for (E e : c) 
       if (result == null || e.compareTo(result) > 0) 
           result = Objects.requireNonNull(e);
       return result;

}
```
> 이 메서드에 빈 컬렉션을 건내면 IllegalArgumentException을 던지니 Optional<E>를 반환하도록 고치는 편이 나을 것이다. (아이템 55)

### 핵심 정리 
* 제네릭 타입과 마찬가지로 클라이언트에서 입력 매개변수와 반환값을 명시적으로 형변환해야 하는 메서드보다 제네릭 메서드가 더 안전하며 사용하기도 쉽다. 
* 타입과 마찬가지로 메서드도 형변환 없이 사용할 수 있는 편이 좋으며 많은 경우 그렇게 하려면 제네릭 메서드가 되어야 한다. 
* 형변환 해줘야 하는 기존 메서드는 제네릭하게 만들자. (아이템 26 로 타입은 사용하지 말라.)