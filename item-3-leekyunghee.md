## private 생성자나 열거 타입으로 싱글턴임을 보증하라 
* `싱글턴`이란 인스턴스를 오직 하나만 생성할 수 있는 클래스
* `함수`와 같은 무상태 객체나 설계상 유일해야 하는 시스템 컴포넌트를 예시로 들 수 있다.
 

### 싱글턴을 만드는 방식 
* public static 멤버가 final 필드인 방식
* 정적 팩토리 메서드를 public static 멤버로 제공하는 방식  
* [x] 두방식 모두 생성자는 private로 감춰두고 유일한 인스턴스에 접근할 수 있는 수단으로 public static 멤버를 하나 마련해둔다. 

* 원소가 하나인 열거 타입을 선언하는 방식 
```java 
public enum Elvis {
    INSTANCE;
    public void leaveTheBuilding() { ... }
}
```

> 핵심 정리 
```
열거 타입 방식의 싱글턴을 만드는게 가장 바람직한 방법이다. 
```