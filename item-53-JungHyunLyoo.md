## 가변인수(varargs) 메서드
명시한 매개변수 타입의 인수를 0개 이상 받을 수 있는 메서드.

가변인수 메서드를 호출하면, 가장 먼저 인수의 개수와 길이가 같은 배열을 만들고 

인수들을 이 배열에 저장한다. 가변인수 메서드 안에서 이 배열을 사용하면 된다.

## 가변인수 활용 예
```java
static int sum(int... args) {
    int sum = 0;
    for (int arg : args)
        sum += arg;
    return sum;
}
/*
 * 실행 예
 * sum() -> 0
 * sum(1,2,3) -> 6
 */
```
## 잘못된 가변인수 활용 예 (인수가 1개 이상이어야 하는 가변인수 메서드)
```java
static int min(int... args) {
    if (args.length == 0)
        throw new IllegalArgumentException("인수가 1개 이상 필요합니다.");
    int min = args[0];
    for (int i = 1; i < args.length; i++)
        if (args[i] < min)
            min = args[i];
        return min;
}
```
위 메서드는 4가지 문제를 가지고 있다.
1. 인수를 0개만 넣어 호출하면 런타임에 실패한다. (컴파일타임에서 검증 불가)
2. 코드가 지저분하다.
3. args 유효성 검사를 명시적으로 해야 한다.
4. min의 초깃값을 Integer.MAX_VALUE로 설정하지 않고는 for-each문을 사용할 수 없다.

아래에 개선된 코드를 보자
## 올바른 가변인수 활용 예 (인수가 1개 이상이어야 하는 가변인수 메서드)
```java
static int min(int firstArg, int... remainingArgs) {
    int min = firstArg;
    for (int arg : remainingArgs)
        if (arg < min)
            min = arg;
    return min;
}
```
4가지 문제가 모두 해결됐다!
1. 런타임 실패 제거.
2. 상대적으로 코드 깔끔.
3. args 유효성 검사가 제거.
4. min값을 첫번째 매개변수를 통해서 강제로 설정하여 자연스럽게 for-each문 활용 가능.
##  기타 가변인수 메서드의 활용 (printf)
- public PrintStream printf(String format, Object ... args)
- public PrintStream printf(Locale l, String format, Object ... args)

## 가변인수 메서드 사용의 주의점
가변인수 메서드는 호출될 때마다 배열을 새로 하나 할당하고 초기화함.

때문에 성능에 이슈가 생길 수 있다.

이를 어느 정도 보완해줄 수 있는 패턴이 있다. 

바로 가변인수로 입력되는 경우를 분류하여, 높은 확률의 경우에는 일반 메소드로 지정하는 패턴이다.
```java
public void foo() { }
public void foo(int a1) { }
public void foo(int a1, int a2) { }
public void foo(int a1, int a2, int a3) { }
public void foo(int a1, int a2, int a3, int... rest) { }
```
여느 성능 최적화와 마찬가지로 이 기법도 보통 때는 별 이득이 없지만, 특수한 상황에선 빛을 발할 것!