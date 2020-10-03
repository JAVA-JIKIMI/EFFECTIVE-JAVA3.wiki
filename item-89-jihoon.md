## [item89] 인스턴스 수를 통제해야 한다면 readResolve 보다는 열거 타입을 사용하라

### 싱글턴 클래스
```java
// 생성자 호출을 막아 인스턴스가 오직 하나만 만들어짐을 보장
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() { ... }
	
    public void leaveTheBuilding() { ... }
}
```
- 이 클래스에 implements Serializable을 추가하는 순간 더 이상 싱글턴이 아니게 된다.
  - 커스텀 직렬를 쓰더라도, 명시적 readObject를 제공하더라도 소용없다.
- 어떤 readObject를 사용하든 이 클래스가 초기화될 때 만들어진 인스턴스와는 별개인 인스턴스가 리턴된다.

- readResolve 기능을 이용하면 readObject가 만들어내 인스턴스를 다른 것으로 대체할 수 있다. 

### Serialaizable을 구현한 싱글턴 클래스의 readResolve 적용
```java
public class Elvis implements Serializable {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() { ... }
    public void leaveTheBuilding() { ... }
	
    // 진짜 Elvis를 리턴하고, 가짜 Elvis는 가비지 컬렉터에 맡긴다.
    private Object readResolve() {
        return INSTANCE;
    }
}
```
- 역직렬화한 객체의 클래스가 readResolve 메서드를 정의해 뒀다면, 역직렬화 후 새로 생성된 객체를 인수로 이 메서드가 호출되고, 이 메서드가 리턴한 객체 참조가 새로 생성된 객체를 대신해 리턴된다. 
- readResolve를 인스턴스 통제 목적으로 사용한다면 클래스 내부의 객체 참조 타입 인스턴스 필드는 직렬화될 필요가 없으므로 transient를 선언해야 한다.
  - 싱글턴에서는 readResolve 메서드가 최초 생성된 인스턴스를 리턴하게 만들어 readObject 메서드가 만들어낸 새로운 인스턴스가 필요 없고, 인스턴스 변수 역시 직렬화할 필요가 없기 때문이다.
```java
public class Elvis implements Serializable {
    public static final Elvis INSTANCE = new Elvis();
	
    // 객체 참조 타입 인스턴스 필드
    private String[] favoriteSongs = {"Hound Dog", "Heartbreak Hotel"};
  
    private Elvis() {
    }
  
    public void printFavorites() {
        System.out.println(Arrays.toString(favoriteSongs));
    }
  
    private Object readResolve() {
        return INSTANCE;
    }
}
```

### 싱글턴을 원소 하나짜리 열거 타입으로 구현
```java
public enum Elvis {
    INSTANCE;
    private String[] favoriteSongs = {"Hound Dog", "Heartbreak Hotel"};
    public void printFavorites() {
        System.out.println(Arrays.toString(favoriteSongs));
    }
}
```
- 열거 타입 싱글턴이 전통적인 싱글턴보다 우수하다.
- 직렬화와 인스턴스 통제가 모두 필요한 클래스를 작성해야 하는데, 컴파일 타임는 어떤 인스턴스들이 있는지 알 수 없는 경우 열거 타입으로 표현 불가능하기 때문에 readResolve를 사용해야 한다.

### 핵심 정리
- 불변식을 통해 인스턴스를 통제해야 한다면 가능한 한 열거 타입을 사용하자
- 여의치 않은 상황에서 직렬화와 인스턴스 통제가 모두 필요하다면 readResolve 메서드를 작성해야 하고, 그 클래스에서 모든 참조 타입 인스턴스 필드를 transient로 선언해야한다.