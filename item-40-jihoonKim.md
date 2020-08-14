## [item40] @Override 애너테이션을 일관되게 사용하라
@Override는 메서드 선언에만 달 수 있으며, 이 애너테이션이 달렸다는 것은 상위 타입의 메서들르 재정의했음을 뜻한다.

```java
// 영어 알파벳 2개로 구성된 문자열을 표현하는 클래스 - 버그 존재
public class Bigram {
	private final char first;
	private final char second;
	
	public Bigram(char first, char second) {
		this.first = first;
		this.second = second;
	}
	public boolean equals(Bigram b) {
		return b.first == first && b.second == second;
	}
	public int hashCode() {
		return 31 * first + second;
	}
	
	public static void main(String[] args) {
		Set<Bigram> s = new HashSet<>();
		for (int i = 0; i < 10; i++)
			for (char ch = 'a'; ch <= 'z'; ch++)
				s.add(new Bigram(ch, ch));
		Sytem.out.println(s.size()); // '260' 출력
	}
}
```
- 똑같은 소문자 2개로 구성된 바이그램 26개를 10번 반복해 집합에 추가한 다음, 그 집합의 크기를 출력한다.  
  Set은 중복을 허용하지 않아 26이 출력될 거 같지만, 실제로는 260이 출력된다.
- equals를 재정의(overriding)한 게 아니라 다중정의(overloading)를 한 것이다.
- Object의 equals를 재정의하려면 매개 변수 타입을 Object로 해야만 했다.
- Object의 equals는 == 연산자와 같이 객체 식별성(identity)만을 확인한다.
- 같은 소문자를 소유한 바이그램 10개 각각이 서로 다른 객체로 인식

```java
// 컴파일 에러가 발생하여 잘못된 코드임을 미리 확인할 수 있다.
@Override public boolean equals(Bigram b) {
	return b.first == first && b.second == second;
}
```

```java
// 올바르게 수정된 코드
@Override public boolean equals(Object o) {
	if (!(o instanceof Bigram))
		return false;
	Bigram b = (Bigram) o;
	return b.first == first && b.second == second;
}
```

### 핵심 정리
상위 클래스의 메서드를 재정의하려는 모든 메서드에 @Override 애너테이션을 달자. 컴파일러가 여러분의 실수를 알려줄 것이다.  
예외는 한 가지뿐이다. 구체 클래스에서 상위 클래스의 추상 메서드를 재정의할 때는 이 애너테이션을 달지 않아도 되나(이 또한, 컴파일러가 알려준다), 단다고 해로울 것도 없다.