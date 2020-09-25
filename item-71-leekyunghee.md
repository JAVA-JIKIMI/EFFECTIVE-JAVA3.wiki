# 필요 없는 검사 예외 사용은 피하라 

![image1](https://madplay.github.io/img/post/2019-03-02-java-checked-unchecked-exceptions-1.png)

### 자바에서 예외는 RuntimeException을 상속하지 않고 꼭 처리해야 하는 Checked Exception(검사 예외)과 반대로 명시적으로 처리하지 않아도 되는 Unchecked Exception(비 검사 예외) 로 구분할 수 있다.

### 검사 예외 - 발생한 문제를 프로그래머가 처리하여 안정성을 높이게끔 해준다. 검사 예외를 과하게 사용하면 오히려 쓰기 불편한 API가 된다. 
* 어떤 메서드가 검사 예외를 던질 수 있다고 선언됐다면 이를 호출하는 코드에서는 catch 블록을 두어 그 예외를  붙잡아 처리하거나 더 바깥으로 던져 문제를 전파해야만 한다. 
*  검사예외를 던지는 메서드는 스트림 안에서 직접 사용할 수 없기 때문에 (아이템 45-48) 자바 8부터는 부담이 더욱 커졌다. 

```java
public static void throwsException(int millisecond) throws IOException {
        
    File file = new File("/test.txt");
    // createNewFile()에서 IOException이 발생하므로 함수 선언부에 throws를 명시하였다. 
    boolean b = file.createNewFile();    
```
* 먼저 이렇게 throws에 명시를 해야 하는 것과 그렇지 않은 것에 대한 차이를 알아보자. 
* 명시를 해야 하는 것은 검사 예외 즉 Checked Exception이다. 목적은 함수 수행 중에 날만한 예외이니 호출하는 측에서는 이를 대비하라. 
* 즉 예외가 있는지 검사하고 예외 발생 시 조치하라 이다. 
* InterruptedException이 그 대표적인 예이다. 

#### 아래 예제를 해석해보면 이렇다 sleep() 함수는 interrupt() 함수 호출 시 InterruptedException이 발생할 수 있으니 대비해야 한다는 것이다. 
```java
public static void sleep(int millisecond) {
    try {
        Thread.sleep(millisecond);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
}
```
* 이 코드와 같이 호출부에서 try - catch로 처리하지 않으면 해당 함수에서 throws 해야 한다. 
* (throwsException 함수 예제처럼) 그렇다 이 의미는 호출부에서 처리하지 않고 이 함수를 호출하는 호출자에게 책임을 떠 넘기겠다는 의미다. 
* 그러나 특별한 이유가 없다면 예외를 검출할 수 있는 최 전방의 위치에서 잡아서 Logging을 하던 로직에 이를 반영하던 하는 것이 좋다. 
* 이 Checked Exception은 통상 발생하더라도 응용프로그램을 계속 운영할 수 있는 상황에서 사용한다. 

> 핵심 정리
* 꼭 필요한곳에만 사용한다면 검사 예외는 프로그램의 안정성을 높여주지만 남용하면 쓰기 어려운 API를 낳는다. API 호출자가 예외 상황에서 복구할 방법이 없다면 비검사 예외를 던지자. 
* 복구가 가능하고 호출자가 그 처리를 해주기를 바란다면 우선 옵셔널을 반환해도 될지 고민하자. 
* 옵셔널만으로는 상황을 처리하기에 충분한 정보를 제공할 수 없을때만 검사 예외를 던지자.    