## private 생성자나 열거 타입으로 싱글턴임을 보증하라 
* `싱글턴`이란 인스턴스를 오직 하나만 생성할 수 있는 클래스
* `함수`와 같은 무상태 객체나 설계상 유일해야 하는 시스템 컴포넌트를 예시로 들 수 있다.
> 클래스를 싱글턴으로 만들 경우 이를 사용하는 곳에서 테스트를 하기 어려워질 수 있다. 

> 타입을 인터페이스로 정의한 다음 그 인터페이스를 구현해서 만든 싱글턴이 아니라면 싱글턴 인스턴스를 mock 구현으로 대체할 수 없다.  

---

### 싱글턴을 만드는 방식 두가지 
## public static 멤버가 final 필드 방식의 싱글턴
```java 
public class Elvis {
    public static final Elvis INSTANCE = new Elvis(); 
    private Elvis() {....}
   
    public void leaveTheBuilding() {....}
}
```
> private 생성자는 public static final 필드인 Elvis.INSTANCE를 초기화할 때 딱 한번만 호출된다. 
> public 이나 protected 생성자가 없으므로 Elvis 클래스가 초기화될 때 만들어진 인스턴스가 전체 시스템에서 하나뿐임이 보장된다. 
- 예외는 단 한가지 권한이 있는 클라이언트는 리플렉션 API(아이템 65)인 AccessibleObject.setAccessible을 사용해 private 생성자를 호출할 수 있다. 
- 이러한 공격을 방어하려면 생성자를 수정하여 두 번째 개체가 생성되려 할 때 예외를 던지게 하면된다. 

### public static 멤버가 final 필드 방식 장점 
* public 필드 방식의 큰 장점은 해당 클래스가 싱글턴임이 API에 명백히 드러난다는 것이다. 
* public static 필드가 final이니 절대로 다른 객체를 참조할 수 없다. 
* 간결함

## 정적 팩토리 방식의 싱글턴   
```java 
public class Elvis {
    public static final Elvis INSTANCE = new Elvis(); 
    private Elvis() {....}
    public static Elvis getInstance() { return INSTANCE; } 
    public void leaveTheBuilding() { ... }
}
```
* Elvis.getInstance는 항상 같은 객체의 참조를 반환하므로 제2의 Elvis 인스턴스란 결코 만들어지지 않다. 

### 정적 팩터리 방식의 장점
1. API를 바꾸지 않고도 싱글턴이 아니게 변경할 수 있다. 
> 유일한 인스턴스를 반환하던 팩토리 메서드가 호출하느 스레드별로 다른 인스턴스를 넘겨주게  할 수 있다.
2. 원한다면 정적 팩토리를 제네릭 싱글턴 팩토리로 만들 수 있다.
3.  정적 팩토리 메서드 참조를 공급자(supplier)로 사용할 수 있다. 
> Elvis::getInstance를 Supplier<Elvis>로 사용하는 식이다. (아이템 43, 44) 

* [x] 두방식 모두 생성자는 private으로 감춰두고 유일한 인스턴스에 접근할 수 있는 수단으로 public static 멤버를 하나 마련해둔다. 

* 둘중 하나의 방식으로 만든 싱글턴 클래스를 직렬화하려면 단순히 Serializable을 구현한다고해서 선언하는 것만으로는 부족하다. 
> 모든 인스턴스 필드를 일시적이라고 선언하고 readResolve 메서드를 제공해야한다. (아이템 89)
> 이렇게 하지 않으면 직렬화된 인스턴스를 역직렬화할 때마다 새로운 인스턴스가 만들어진다. - 가짜 Elvis가 탄생
> 가짜 Elvis 탄생을 예방하고 싶다면 Elvis 클래스에 다음 readResolve 메서드를 추가하자. 

```java
// 싱글턴임을 보장해주는 readResolve 메서드
private Object readResolve() {
    //  진짜 Elvis를 반환하고 가짜 Elvis는 가비지 컬렉터에 맡긴다. 
    return INSTANCE;
}
```

## 열거 타입 방식의 싱글턴 - 바람직한 방법 
```java
public enum Elvis {
    INSTANCE;
    pulblic void leaveTheBuilding() { ... }
}
```
* public 필드 방식과 비슷하지만 더 간결하고 추가 노력없이 직렬화할 수 있다.
* 복잡한 직렬한 상황이나 리플렉션 공격에서도 제2의 인스턴스가 생기는 일을 완벽히 막아준다. 
* 원소가 하나뿐인 열거 타입이 싱글턴을 만드는 가장 좋은 방법이다. 


### 정적 팩토리 메서드를 public static 멤버로 제공한다. 
```java
public class Elvis {
    private static final  Elvis  INSTACE = new Elvis();
    private Elvis () { ...n }
    public static Elvis getInstance() { return INSTANCE; )

    publix void leaveTheBuilding() { ... }
} 
```
* Elvis.geInstance는 항상 같은 객체의 참조를 반환하므로 제2의 Elvis 인스턴스란 결코 만들어지지 않다. 




> 핵심 정리                                                                             
```
열거 타입 방식의 싱글턴을 만드는게 가장 바람직한 방법이다. 
```