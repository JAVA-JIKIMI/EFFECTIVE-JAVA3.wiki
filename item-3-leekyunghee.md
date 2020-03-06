## private 생성자나 열거 타입으로 싱글턴임을 보증하라 
* `싱글턴`이란 인스턴스를 오직 하나만 생성할 수 있는 클래스
* `함수`와 같은 무상태 객체나 설계상 유일해야 하는 시스템 컴포넌트를 예시로 들 수 있다.
 

### 싱글턴을 만드는 방식 두가지 
* public static 멤버가 final 필드인 방식
```java 
public class Elvis {
    public static final Elvis INSTANCE = new Elvis(); 
    private Elvis() {....}
   
    public void leaveTheBuilding() {....}
}
```
> private 생성자는 public static final 필드인 Elvis.INSTANCE를 초기화할 때 딱 한번만 호출된다. 
> public 이나 protected 생성자가 없으므로 Elvis 클래스가 초기화될 때 만들어진 인스턴스가 전체 시스템에서 하나뿐임이 보장된다 
  예외는 단 한가지 권한이 있는 클라이언트는 리플렉션 API(아이템 65)인 AccessibleObject.setAccessible을 사용해 private 생성자를 호출할 수 있다. 
  이러한 공격을 방어하려면 생성자를 수정하여 두 번째 개체가 생성되려 할 때 예외를 던지게 하면된다. 

* 정적 팩토리 메서드를 public static 멤버로 제공하는 방식  
```java 
public class Elvis {
    public static final Elvis INSTANCE = new Elvis(); 
    private Elvis() {....}
    public static Elvis getInstance() { return INSTANCE; } 
    public void leaveTheBuilding() { ... }
}
```
* Elvis.getInstance는 항상 같은 객체의 참조를 반환하므로 제2의 Elvis 인스턴스란 결코 만들어지지 않다. 

* [x] 두방식 모두 생성자는 private으로 감춰두고 유일한 인스턴스에 접근할 수 있는 수단으로 public static 멤버를 하나 마련해둔다. 




* 원소가 하나인 열거 타입을 선언하는 방식 
```java 
public enum Elvis {
    INSTANCE;
    public void leaveTheBuilding() { ... }
}
```
> public 이나 protected 생성자가 없으므로 Elvis 클래스가 초기화될 때 만들어진 인스턴스가 전체 시스템에서 하나뿐임을 보장된다.  

### 정적 팩토리 메서드를 public static 멤버로 제공한다. 
public class Elvis {
    private static final  Elvis  INSTACE = new Elvis();
    private Elvis () { ...n }
    public static Elvis getInstance() { return INSTANCE; )

    publix void leaveTheBuilding() { ... }
} 
* Elvis.geInstance는 항상 같은 객체의 참조를 반환하므로 제2의 Elvis 인스턴스란 결코 만들어지지 않다. 




> 핵심 정리                                                                             
```
열거 타입 방식의 싱글턴을 만드는게 가장 바람직한 방법이다. 
```