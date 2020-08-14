# Ordinal 인덱싱 대신 EnumMap을 사용하라

```java
class Plant {
	enum LifeCycle { ANNUAL, PERENNIAL, BIENNIAL }
	
	final String name;
	final LifeCycle lifeCycle;

	Plant(String name, LifeCycle lifeCycle) {
		this.name = name;
		this.lifeCycle = lifeCycle;
	}

	@Override public Sring toString() {
		return name;
	}
}
```
위 코드는 식물을 나타낸 간단한 클래스이다.

배열이나 리스트에서 원소를 꺼낼 때 ordinal 메서드로 인덱스를 얻는 경우가 있는데 어떤 단점이 있는지 아래 코드 예시를 통해 보여준다.

```java
Set<Plant>[] plantsByLifeCycleArr =
        (Set<Plant>[]) new Set[Plant.LifeCycle.values().length];
for (int i = 0; i < plantsByLifeCycleArr.length; i++)
    plantsByLifeCycleArr[i] = new HashSet<>();
for (Plant p : garden)
    plantsByLifeCycleArr[p.lifeCycle.ordinal()].add(p);
// 결과 출력
for (int i = 0; i < plantsByLifeCycleArr.length; i++) {
    System.out.printf("%s: %s%n",
            Plant.LifeCycle.values()[i], plantsByLifeCycleArr[i]);
```

위 코드는 몇가지 문제가 있다.

1. 배열과 제네릭은 잘 호한되지 않는데, 같이 사용하였다.
2. 출력 시 직접 레이블을 달아야 한다. (단순 인덱스는 의미를 알지 못하기 때문에)
3. 열거 타입과 달리 타입 안전하지 않기 때문에 잘못된 정수를 사용할 가능성이 있다.

대신 아래 코드처럼 `EnumMap`을 사용가능하다. `EnumMap`은 열거 타입을 키로 사용하도록 설계된 아주 빠른 Map 구현체이다.

```java
// 코드 37-2 EnumMap을 사용해 데이터와 열거 타입을 매핑한다. (227쪽)
Map<Plant.LifeCycle, Set<Plant>> plantsByLifeCycle =
        new EnumMap<>(Plant.LifeCycle.class);
for (Plant.LifeCycle lc : Plant.LifeCycle.values())
    plantsByLifeCycle.put(lc, new HashSet<>());
for (Plant p : garden)
    plantsByLifeCycle.get(p.lifeCycle).add(p);
System.out.println(plantsByLifeCycle);
```

더 짧고 명료하고 안전하고 성능도 원래 버전과 비등하다. 안전하지 않은 형변환은 쓰지 않고, 맵의 키인 열거 타입이 그 자체로 출력용 문자열을 제공하니 출력 결과에 직접 레이블을 달 일도 없다. 나아가 배열 인덱스를 계산하는 과정에서 오류가 날 가능성도 원천봉쇄된다.

스트림(아이템 45)을 사용해 맵을 관리하면 코드를 더 줄일 수 있다. 다음은 앞 예의 동작을 거의 그대로 모방한 가장 단순한 형태의 스트림 기반 코드이다.

```java
System.out.println(Arrays.stream(garden)
				.collect(groupingBy(p -> p.lifeCycle)));
```

위 코드는 EnumMap이 아닌 고유한 맵 구현체를 사용했기 때문에 EnumMap을 써서 얻은 공간과 성능 이점이 사라진다는 문제가 있다. 아래 코드는 위 코드의 개선된 버전이다.

```java
Arrays.stream(garden)
		.collect(groupingBy(p -> p.lifeCycle,
			() -> new EnumMap<>(LifeCycle.class), toSet())));
```

> 배열의 인덱스를 얻기 위해 ordinal을 쓰는 것을 일반적으로 좋지 않으니, 대신 EnumMap을 사용하라. 다차원 관계는 EnumMap<..., EnumMap<...>>으로 표현하라. 애플리케이션 프로그래머는 Enum.ordinal을 (웬만해서는) 사용하지 말아야 한다(아이템 35)

