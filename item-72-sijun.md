# 표준 예외를 사용하라

자바 라이브러리는 대부분 API에서 쓰기에 충분한 수의 예외를 제공하며, 이들을 재사용하는 것이 좋다.

우선 표준 예외가 아닌 Custom Exception를 사용하는 예시이다.

```java
package test;

public class SampleException extends Exception {

    int number;

    public SampleException(int number) {
        this.number = number;
    }

    @Override
    public String toString() {
        return "SampleException{number=" + number + '}';
    }
}
```

```java
package test;

public class Test {

    public static void main(String[] args) throws SampleException {

        throw new SampleException(13);
    }
}

/**
---------------결과-----------------------------------
Exception in thread "main" SampleException{number=13}
	at test.Test.main(Test.java:7)

Process finished with exit code 1
*/
```

위 코드처럼 직접 설계 시, 다른 사람이 익히기 어려울 수 있고, 메모리 사용량도 증가하는 등의 다양한 단점이 있다. 이에 표준 예외를 사용하는 것이 적합하며 아래는 표준 예외의 몇가지 예시이다.

- IllegalArgumentException: 부적절한 arguments 값을 넘길 때 던지는 예외

    ex) 반복 횟수를 지정하는 매개변수에 음수를 건낼 때

- IllegalStateException: 대상 객체의 상태가 호출된 메서드를 수행하기에 적합하지 않을 때 던지는 예외

    ex) 제대로 초기화 하지 않은 객체를 사용하려 할 때

메서드가 던지는 예외 중 특수한 케이스는 따로 구분해 쓴다.

- NullPointerException > IllegalArgumentException
    - null 값을 허용하지 않는 메서드
- IndexOutOfBoundsException > IllegalARgumentException
    - sequence의 허용 범위를 넘길 때

- ConcurrentModificationExcpetion: 단일 스레드에서 사용하려고 설계한 객체를 여러 스레드가 동시에 수정하려 할 때 던지는 예외
- UnsupportedOperationException: 클라이언트가 요청한 동작을 대상 객체가 지원하지 않을 때

    ex) 원소를 넣을 수만 있는 List를 구현체에 대고 누군가 remove 메서드를 호출하면 이 예외를 던질 것이다.

    위에 소개된 Exception들은 상호 배타적이지 않기에, 선택에 어려움이 있을 수 있다.

    예를들어, 카드 덱에 남은 카드 중 인수로 받은 만큼 카드를 뽑는다고 했을 때, IllegalArgumentException이나 IllegalStateException이 둘다 가능하다.

    이럴 경우 인수 값이 무엇이었든 어차피 실패했을거라면 IllegalStateException, 그렇지 않으면 IllegalArgumentExceptino을 던지자.

    그 외 Exception은 아래 API에서 확인 가능하다.

    [https://docs.oracle.com/javase/8/docs/api/java/lang/Exception.html](https://docs.oracle.com/javase/8/docs/api/java/lang/Exception.html)