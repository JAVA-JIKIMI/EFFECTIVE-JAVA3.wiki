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
// null을 리턴하는 메서드를 사용하기 위해서는 항상 이와 같은 방어코드를 넣어줘야 한다.
List<Cheese> cheeses = shop.getCheeses();
if (cheeses != null && cheeses.contains(Cheese.STILTON))
	System.out.println("좋았어, 바로 그거야.");
```

빈 컨테이너를 할당하여 리턴하는 것이 null 리턴보다 나은 점
- 성능 저하의 주범이라고 확인되지 않는 한 이 정도 성능 차이는 신경 쓸 수준이 못 된다.
- 빈 컬렉션과 배열은 굳이 새로 할당하지 않고도 리턴할 수 있다.

```java
// 빈 컬렉션을 리턴하는 올바른 예
public List<Cheese> getCheeses() {
	return new ArrayList<>(cheesesInStock);
}
```

매번 똑같은 빈 '불변'컬렉션을 리턴(최적화는 꼭 필요할 때만 사용하자)
- Colections.emptyList
- Colections.emptySet
- Colections.emptyMap

```java
public List<Cheese> getCheeses() {
	return cheesesInStock.isEmtpy() ? Collections.emptyList()
		: new ArrayList<>(cheesesInStock);
}
```

배열을 쓸 때에도 null을 반환하지 말고 길이가 0인 배열을 리턴하라
```java
// 길이가 0일 수도 있는 배열을 리턴하는 올바른 방법
public Cheese[] getCheeses() {
	return cheesesInStock.toArray(new Cheese[0]);
}
```

길이 0짜리 배열을 미리 선언해두고 매번 그 배열을 반환하면 된다. 길이 0인 배열은 모두 불변이기 때문이다.
```java
private static final Cheese[] EMTPY_CHEESE_ARRAY = new Cheese[0];

public Cheese[] getCheeses() {
	return cheesesInStock.toArray(EMTPY_CHEESE_ARRAY);
}
```

단순히 성능을 개선할 목적으로 toArray에 넘기는 배열을 미리 할당하는 건 추천하지 않는다.(오히려 성능이 떨어진다는 연구 결과도 있다. [shipilev16](https://shipilev.net/blog/2016/arrays-wisdom-ancients/))
```java
return cheesesInStock.toArray(new Cheese[cheesesInStock.size()]);
```
array identity를 사용한다면 문제가 될 수 있다.

http://asuraiv.blogspot.com/2015/06/java-list-toarray.html
