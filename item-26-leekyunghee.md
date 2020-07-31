## Raw 타입(타입 매개변수가 없는 제네릭 타입)은 사용하지 말라  
### 제네릭 클래스 혹은 제네릭 인터페이스란?
#### 클래스와 인터ㅔ이스 선언에 타입 매개변수(type parameter)가 쓰일 경우 
> List 인터페이스는 원소의 타입을 나타내는 타입 매개변수 E를 받는다. 
> 인터페이스의 완전한 이름은 List<E>지만 짧게 그냥 List 라고도 자주쓴다. 

* 제네릭 타입은 일련의 매개변수화 타입을 정의한다. **(클래스/인터페이스 이름 + <타입>)**  
* Raw type이란 List<E>의 Raw 타입은 List다. 
* Raw type은 타입 선언에서 제네릭 타입 정보가 전부 지워진 것처럼 동작하는데 제네릭이 도래하기 전 코드와 호환되도록 하기 위한 궁여지책이라 할 수 있다. 
* Raw type도 함께 정의된다.  

```java
매개변수화된 컬렉션 타입 - 타입 안전성 확보
private final Collection<Stamp> stamps = ...;

// 컴파일러가 인지하게 됨 
// 컴파일러는 컬렉션에서 원소를 꺼내는 모든 곳에 보이지 않는 형변환을 추가하여 절대 실패하지 않음을 보장한다.  

```

## List같은 Raw 타입은 사용해서는 안되나 List<Object> 처럼 임의 객체를 허용하는 매개변수화 타입은 

## 괜찮다. 

* Raw 타입인 List와 매개변수화 타입은 List<Object>의 차이

> List는 제네릭 타입에서 완전히 발을 뺀 것이고 List<Object>는 모든 타입을 허용한다는 의사를 컴파일러에 명확히 전달 

> 매개변수로 List를 받는 메서드에 List<String>을 넘길 수 있지만 List<Object>를 받는 메서드에는 넘길 수 없다. 

## 제네릭의 하위 타입 규칙 
> List<String>은 Raw 타입인 List의 하위 타입이지만 List<Object>의 하위 타입은 아니다. 

```java
// 코드 26-4 런타임에 실패한다. - unsafeAdd 메서드가 Raw 타입(List)을 사용
public class Raw {
    public static void main(String[] args) {
        List<String> strings = new ArrayList<>();
        unsafeAdd(strings, Integer.valueOf(42));
        String s = strings.get(0); // 컴파일러가 자동으로 형변환 코드를 넣어준다.
    }

    private static void unsafeAdd(List list, Object o) {
        list.add(o);     // [unchecked] call to add(E) as member of the raw type List
    } 
}
```


> 핵심 정리 
```
Raw 타입을 사용하면 런타임에 예외가 일어날 수 있으니 사용하면 안된다. 
Set<Object>와 Set<?>은 안전하지만 로 타입인 Set은 안전하지 않다. 
```
