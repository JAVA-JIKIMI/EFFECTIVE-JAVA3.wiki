# [item 89]인스턴스 수를 통제해야 한다면 readResolve보다는 열거 타입을 사용하라

```java
public class Elvis {
	public static final Elvis INSTANCE = new Elvis();
	private Elvis();

	public void leaveTheBuilding() {...}
}
```

- 위와 같은 싱글턴 패턴 클래스에 implements Serializable 을 추가하는 순간 더이상 싱글턴이 아니게 된다.
- 기존 이 클래스가 초기화될 때 사용된 인스턴스와는 별개인 인스턴스를 readObject가 반환하기 때문이다.

### first draft - readResolve로 클래스 초기화 때 만들어진 인스턴스 반환

```java
private Object readResolve() {
	return INSTANCE();
}
```

- readResolve는 인스턴스를 역직렬화 할 경우에 기존 역직렬화할 때 사용했던 인스턴스를 불러와 인스턴스가 오직 하나만 만들어질 수 있게 보장해주는 역할을 한다.
- readResolve 기능을 이용하면 readObject가 만들어낸 인스턴스를 다른 것으로 대체할 수 있다. 
메서드를 적절히 정의해 둔다면, 역직렬화된 새 객체를 인수로 하여 메서드가 호출되고, 기존 (직렬화 하기전인) 객체 참조가 반환된다. 이후 역직렬화된 새 객체는 가비지 컬렉션 대상이 된다.
- 문제점) readResolve를 인스턴스 통제 목적으로 사용한다면 객체 참조 타입 인스턴스 필드는 모두 transient로 선언해야 한다.

### 해결책

```java
public enum Elvis {
	INSTANCE;
	private String[] favoriteSongs = 
		{"Hound Dog", "Heartbreak Hotel"};
	private void printFavourites() {
		System.out.println(Arrays.toString(favoriteSongs));
	}
}
```

- 직렬화 가능한 인스턴스 통제 클래스를 열거 타입을 이용해 구현하면 선언한 상수 외에 다른 객체는 존재하지 않음을 자바가 보장해준다.
- 공격자가 AccessibleObject.setAccessible 메서드와 같은 특권 메서드를 사용했을 때는 예외다.