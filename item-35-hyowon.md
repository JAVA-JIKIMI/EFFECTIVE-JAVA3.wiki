# [item35] ordinal 메서드 대신 인스턴스 필드를 사용하라


대부분의 열거 타입 상수는 자연스럽게 하나의 정숫값에 대응되고,

열거 타입은 해당 상수가 그 열거 타입에서 몇 번째 위치인지를 반환하는 ordinal이라는 메서드를 제공한다.

## 그러나 이 **메서드를 사용하지 말자.**

```java
public enum Ensemble {
	SOLO, DUET, TRIO, QUARTET, QUINTET,
	SEXTET, SEPTET, OCTET, NONTET, DECTET;
	public int numberOfMusicians() { return ordinal() + 1; }
}
```

동작은 하지만 유지보수하기 끔찍한 코드!

1. 상수 선언 순서를 바꾸는 순간 numberOfMusicians가 오동작한다.
2. 이미 사용중인 정수값에 다른 상수를 추가할 수 없다.(예: 연주자가 둘다 8명인 8중주(Octet), 복4중주(double quartet)를 동시에 선언 불가)
3. 값을 중간에 비워둘 수 없다. (예: 1, 2, 5 (X))

## 해결책

열거 타입 상수에 연결된 값은 ordinal 메서드를 사용하는 대신 **인스턴스 필드에 저장**한다.

```java
public enum Ensemble {
	SOLO(1), DUET(2), TRIO(3), QUARTET(4), QUINTET(5),
	SEXTET(6), SEPTET(7), OCTET(8), DOUBLE_QUARTET(8),
	NONTET(9), DECTET(10), TRIPLE_QUARTET(12);

	public final int numberOfMusicians;
	Ensemble(int size) { this.numberOfMusicians = size; }
	public int numberOfMusicians() { return numberOfMusicians; }
}
```

> "대부분 프로그래머는 이 메서드를 쓸 일이 없다. 이 메서드는 EnumSet과 EnumMap 같이 열거 타입 기반의 범용 자료구조에 쓸 목적으로 설계되었다." - Enum API documentation