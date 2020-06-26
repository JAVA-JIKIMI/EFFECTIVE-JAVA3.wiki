# [item 5]자원을 직접 명시하지 말고 의존 객체 주입을 사용하라

정적 유틸리티나 싱글턴 패턴을 사용해 코드를 짜게 되면 해당 객체는 오직 한 종류의 인스턴스만 생성할 수 있다.

## 정적 유틸리티를 잘못 사용한 예

```java
//정적 유틸리티
public class SpellChecker {
    private static final Lexicon dictionary = new Lexicon("english"); // 사전이 하나뿐이다.

    private SpellChecker() {} // 객체 생성 방지

    public static boolean isValid(String word) {...}
    public static List<String> suggestions(String typo) {...}
}

public class Main {
	public static void main(String[] args) {
		SpellChecker.isValid("hypopotamus");
  }
}
```

## 싱글턴을 잘못 사용한 예

```java
//싱글턴
public class SpellChecker {
    private final Lexicon dictionary = new Lexicon(); // 사전이 하나뿐이다

    private SpellChecker() {} // 객체 생성 방지
    public static SpellChecker INSTANCE = new SpellChecker();

    public boolean isValid(String word) {}
    public List<String> suggestions(String type) {}
}

public class Main {
	public static void main(String[] args) {
		SpellChecker.INSTANCE.isValid("Hippopotamus");
  }
}
```

- 사전 하나만 가지고 여러 상황에 대응하는 것은 현실적으로 불가능
- 만약 영어 사전 말고 중국어 사전이 필요하다면? 영어 중 특수 용어 사전이 필요하다면? 테스트용 사전이 필요하다면?
- **여러 사전을 사용할 수 있도록 코드 수정이 필요**

## **대안 1. 필드에서 final을 제거하고 setter 메서드를 사용해 다른 사전으로 교체한다**

- 오류가 발생하기 쉽고, (code, data heap 영역을 공유하는) 멀티스레드 환경에서 사용불가

## **대안 2. 의존 객체 주입 패턴을 사용한다.**

```java
// 의존 객체 주입 패턴
public class SpellChecker {
    private final Lexicon dictionary;

    public SpellChecker(Lexicon dictionary) {
        this.dictionary = Objects.requireNonNull(dictionary);
    }

    public boolean isValid(String word) { return false;}
    public List<String> suggestions(String typo) { return null;}
}
```

- dictionary라는 자원 하나를 사용한데다, 외부에서 어떤 의존성을 주입하던지 상관없이 잘 동작한다.
- final로 불변을 보장하여 여러 클라이언트가 의존 객체들을 안심하고 공유할 수 있다.

## +팩터리 메서드 패턴

유사한 방식으로 팩터리 메서드 패턴이 있다.

```java
Mosaic create(Supplier<? extends Tile> tileFactory) { ... }
```

- 클라이언트가 제공한 팩터리가 생성한 타일들로 구성된 모자이크를 만드는 메서드
- 자신이 명시한 타입의 하위 타입이면 무엇이든 생성할 수 있는 팩터리를 넘긴다.
- 인터페이스 Supplier<T>가 팩터리를 구현한 완벽한 예로, Supplier를 입력으로 받는 메서드는 일반적으로 한정적 와일드카드 타입(bounded wildcard type)을 사용해 팩터리의 타입 매개변수를 제한한다.

## 의존객체주입의 단점

- 의존객체주입을 사용하면 유연성과 테스트 용이성을 개선해주지만, 의존성 주입의 수가 늘 수록 코드가 어지러워진다.
- 대거(Dagger), 주스(Guice), 스프링(Spring) 같은 의존 객체 주입을 대신해주는 프레임워크를 사용하면 이런 어지러움을 해소할 수 있다.

## 정리

클래스가 내부적으로 하나 이상의 자원에 의존하고 그 자원이 클래스 동작에 영향을 준다면 의존 객체 주입을 사용하라. 의존 객체 주입은 변경이 필요없는 부분은 그대로 두되, 변경이 필요한 자원을 생성자를 통해 외부에서 주입받아 사용하자. 이 방법은 클래스의 유연성, 재사용성, 테스트 용이성을 개선해준다.