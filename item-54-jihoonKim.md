## [item54] null이 아닌, 빈 컬렉션이나 배열을 반환하라

```java
// 따라 하지 말 것! - 재고가 없다고 특별 취급할 이유는 없다.

private final List<Cheese> cheesesInStock = ...;

/**
 * @return 매장 안의 모든 치즈 목록을 반환한다.
 * 	단, 재고가 하나도 없다면 null을 반환한다.
 */
public List<Cheese> getCheeses() {
	return cheesesInStock.isEmtpy() ? null
		: new ArrayList<>(cheesesInStock);
}
```
```java
// client 측에서 null을 리턴하는 메서드를 사용하기 위해서는 항상 이와 같은 방어코드를 넣어줘야 한다.
List<Cheese> cheeses = shop.getCheeses();
if (cheeses != null && cheeses.contains(Cheese.M\ozzarell
	...
}
```
<br>

### 빈 컨테이너를 할당하여 리턴하는 것이 null 리턴보다 나은 점
- 성능 저하의 주범이라고 확인되지 않았다면 이 정도 성능 차이는 거의 없다.
- 빈 컬렉션과 빈 배열은 새로 할당하지 않고도 리턴할 수 있다.
<br>

### 빈 컬렉션 리턴

```java
// 빈 컬렉션을 리턴하는 올바른 예
public List<Cheese> getCheeses() {
	return new ArrayList<>(cheesesInStock);
}
```
<br>

매번 똑같은 빈 '불변(immutable)'컬렉션을 리턴하여 최적화
- Colections.emptyList()
- Colections.emptySet()
- Colections.emptyMap()

```java
// 최적화 - 빈 '불변(immutable)'컬렉션 리턴(꼭 필요할 때만 사용하고, 성능 개선이 되는지 확인 필수)
public List<Cheese> getCheeses() {
	return cheesesInStock.isEmtpy() ? Collections.emptyList()
		: new ArrayList<>(cheesesInStock);
}
```
> 참고)  
> 불변은 Thread-safe하다.
> 불변에 add와 같은 변화를 시도한다면 UnsupportedOperationException이 발생할 수 있으므로, 조심히 사용해야 한다.

<br>

### 길이가 0인 배열 리턴
```java
// 길이가 0일 수도 있는 배열을 리턴하는 올바른 방법
public Cheese[] getCheeses() {
	return cheesesInStock.toArray(new Cheese[0]);
}
```
> 참고)  
> \<T> T[] List.toArray(T[] a) 메서드는 a의 사이즈가 크면 a 안에 원소를 담아 리턴한다.  
> a의 사이즈가 List보다 작으면 T[] 타입을 새로 만들어 그 안에 원소를 담아 반환한다.  
> cheesesInStock의 사이즈가 1 이상이면 배열을 새로 생성해 리턴하고, 사이즈가 0이면 0인 배열을 새로 생성해 리턴한다.  
<br>

```java
// 최적화 - 길이 0짜리 배열을 미리 선언해두고 매번 그 배열을 반환(길이 0인 배열은 모두 불변)
private static final Cheese[] EMTPY_CHEESE_ARRAY = new Cheese[0];

public Cheese[] getCheeses() {	
	return cheesesInStock.toArray(EMTPY_CHEESE_ARRAY);
}
> 참고)  
> cheesesInStock의 사이즈가 1 이상이면 배열을 새로 생성해 리턴하고, 사이즈가 0이면 EMPTY_CHEESE_ARRAY를 리턴한다.  
> array identity를 사용한다면 문제가 될 수 있기에, 모든 곳에 위 코드로 치환하는 것은 유효하지 않다.(https://shipilev.net/blog/2016/arrays-wisdom-ancients/)  

단순히 성능 개선 목적으로 toArray에 넘기는 배열을 미리 할당하는 건 오히려 [성능이 떨어진다는 연구 결과](https://shipilev.net/blog/2016/arrays-wisdom-ancients/)도 있다.
```java
// 나쁜 예
return cheesesInStock.toArray(new Cheese[cheesesInStock.size()]);
```
array identity를 사용한다면 문제가 될 수 있다.

### 핵심 정리
null은 예외처리가 필요하기 때문에, **빈 배열이나 빈 컬렉션을 리턴**하라.