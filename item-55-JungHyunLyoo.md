## 값을 반환할 수 없는 메서드가 취할 수 있는 선택지
### java 8 이전

1. throw Exception
2. null 반환

예외는 진짜 예외적인 상황에서만 사용해야 하며(item 69) 예외를 생성할 때 스택 추적 전체를

캡처하기 때문에 비용↑

null을 반환하면 클라이언트에서 부담↑

### java 8 이후

3. Optional<T> 반환
```java
String str = "hello";

Optional<String> o = Optional.ofNullable(str); // str이 null이면 빈 Optional 객체 반환
```
Optional<T>는 null이 아닌 T타입 참조를 하나 담거나, 혹은 아무것도 담지 않을 수 있다.

Optional은 원소를 최대 1개 가질 수 있는 '불변' 컬렉션이다.

## Optional을 반환하는 메서드 변환 예
item30에 아래의 코드가 있었다.
```java
public static <E extends Comparable<E>> E max(Collection<E> c) {

    if (c.isEmpty())
        throw new IllegalArgumentException("빈 컬렉션");

    E result = null;

    for (E e : c)
        if (result == null || e.compareTo(result) > 0)
            result = Objects.requireNonNull(e);

    return result;

}
```
Optional을 이용하여 이렇게 변환할 수 있다.
```java
public static <E extends Comparable<E>> Optional<E> max(Collection<E> c) {

    if (c.isEmpty())
        return Optional.empty();//적절한 정정 팩터리 메서드 사용

    E result = null;

    for (E e : c)
        if (result == null || e.compareTo(result) > 0)
            result = Objects.requireNonNull(e);

    return Optional.of(result);//적절한 정정 팩터리 메서드 사용

}
```
위 코드를 스트림을 이용해 더 짧게 변환할 수 있다.

스트림의 종단 연산 중 상당수가 옵셔널을 반환하기 때문!

```java
public static <E extends Comparable<E>> Optional<E> max(Collection<E> c) {
    return c.stream().max(Comparator.naturalOrder());
}
```

## null과 throw Exception 대신 Optional을 선택하는 기준?

Optional은 반환값이 없을 수도 있음을 API 사용자에게 명확히 알려준다.

사용자가 반환값이 없을 경우를 필수로 대비해야 할 때 Optional을 사용하면 좋을 것이다.

아래는 Optional을 반환받은 사용자가 취할 수 있는 예시이다.

1. 기본값 정하기
```java
String str = max(words).orElse("no words");
```
2. 예외 던지기
```java
Toy myToy = max(toys).orElseThrow(SimpleException::new); 
//예외 팩터리 전달. 실제로 예외가 일어나지 않으면 예외 생성 비용은 들지 않음
```
3. 값이 채워져 있다고 가정하기
```java
Element lastNobleGas = max(Elements.NOBLE_GASES).get();
```

그런데 때때로 기본값을 정해두는 비용이 부담될 수가 있다.

그럴 땐 Supplier<T>를 인수로 받는 orElseGet을 사용하면 그 비용을 낮출 수 있다.

왜냐하면 기본값이 처음 필요할 때, Supplier<T>를 사용해 생성하기 때문.

Supplier는 Optional이 null일 때만 실행된다!

## Optional.orElse vs Optional.orElseGet
### Optional.orElse
```java
private static String wontRunThis() { 
    System.out.println("Won't run this"); 
    return "foo"; 
} 
public void optional1() { 
    String o = Optional.of("Hello World!").orElse(wontRunThis()); 
    System.out.println("Result : " + o); 
}
```
### result
```
Won't run this 
Result : Hello World!
```
### Optional.orElseGet
```java
private static String wontRunThis() { 
    System.out.println("Won't run this"); 
    return "foo"; 
} 
public void optional2() { 
    String o = Optional.of("Hello World!").orElseGet(() -> wontRunThis()); 
    System.out.println("Result : " + o); 
}
```
### result
```
Result : Hello World!
```
출처 https://itstory.tk/entry/Java-8-OptionalorElse-vs-OptionalorElseGet [덕's IT Story]

## Optional을 받은 사용자가 이용할 수 있는 기타 메서드
앞서의 기본 메서드로 처리하기 어려운 경우, filter, map, flatMap, ifPresent 등의 고급 메서드들로

적절한 처리를 할 수 있다. 그리고 최후의 수단으로 isPresent메서드를 사용할 수 있다.

하지만 웬만하면 이 메서드들 말고 상단의 나열된 메서드를 통해 처리하자.

그것이 더 짧고 명확하고 용법에 맞는 코드이다. 아래의 코드는 isPresent가 사용된 예시이다.

```java
Optional<ProcessHandle> parentProcess = ph.parent();
System.out.println(
    "부모 PID: " + (parentProcess.isPresent() ?
    String.valueOf(parentProcess.get().pid()) : "N/A")
);
```

이 코드는 다음과 같이 다듬을 수 있다.

```java
System.out.println("부모 PID: " +
    ph.parent().map(h -> String.valueOf(h.pid())).orElse("N/A"));
```

스트림을 사용할 수 있는 java 8에서는 이렇게 처리하는 경우도 많다.
```java
streamOfOptionals.filter(Optional::isPresent).map(Optional::get)
```

java 9에서는 Optional에 stream() 메서드가 추가되었다.
```java
streamOfOptionals.flatMap(Optional::stream)
```

## wrapper class를 위한 Optional
박싱된 기본 타입을 담는 옵셔널은 기본 타입 자체보다 무겁다. 두 겹이나 감싸기 때문.

그래서 자바 API 설계자는 int, long, double 전용 Optional class들을 준비해놨다.

- OptionalInt
- OptionalLong
- OptionalDouble

이 클래스들도 Optional<T>가 제공하는 메서드를 거의 다 제공한다.

단 '덜 중요한 기본 타입'용인 Boolean, Byte, Character, Short, Float은 예외라고 한다.

## Optional을 Map의 value로 사용하지 말자
사용하게 된다면, Map 안에 키가 없다는 사실을 나타내는 방법이 두가지가 된다.

1. key 자체가 없는 경우
2. value가 빈 Optional인 경우

쓸데없이 복잡성만 높여서 혼란과 오류 가능성을 키울 뿐이다.

Optional을 컬렉션의 key, value나 배열의 원소로 사용하는 게 적절한 상황은 거의 없다.