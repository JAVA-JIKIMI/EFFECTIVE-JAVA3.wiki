오랜시간 다같이 고민했던 <와일드카드와 정규 타입 매개변수(T, E 등)의 차이>에 대해 답을 얻은 것 같다.

ibm 개발자 페이지에서 도움을 얻을 수 있었다. (https://www.ibm.com/developerworks/library/j-jtp04298/index.html)

위 페이지의 Contents > Wildcard capture 에 우리가 원하는 내용이 딱 있었다.

먼저 Box라는 인터페이스와 Box를 rebox하는 메서드가 있다.

```java
public interface Box<T> {
    T get();
    void put(T element);
}

public void rebox(Box<?> box) {
    box.put(box.get());
}
```
rebox 메서드를 호출해본다고 생각해보자.

위 메소드는 호출될 때 결정될 와일드카드 타입의 객체를 꺼낸 후 다시 집어넣는 자연스러운

하지만 아래의 rebox메서드를 실행하면 다음과 같은 에러가 뜬다.
```
Rebox.java:8: put(capture#337 of ?) in Box<capture#337 of ?> cannot be applied
   to (java.lang.Object)
    box.put(box.get());
       ^
```

