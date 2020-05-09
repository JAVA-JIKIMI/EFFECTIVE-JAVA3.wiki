오랜시간 다같이 고민했던 <와일드카드와 정규 타입 매개변수 T의 차이>에 대해 

답을 얻은 것 같다.

ibm 개발자 페이지에서 도움을 얻을 수 있었다. 

(https://www.ibm.com/developerworks/library/j-jtp04298/index.html)

위 페이지의 Contents > Wildcard capture 에 우리가 원하는 내용이 딱 있었다.

## Box 예제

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

위 메소드의 호출부가 컴파일 될 때 매개변수의 와일드카드 타입이 결정된다.

그리고 box내의 객체를 get한 후 다시 put한다.

별다른 오류가 없을 것 같지만 사실 다음과 같은 에러가 뜬다.
```
Rebox.java:8: put(capture#337 of ?) in Box<capture#337 of ?> cannot be applied
   to (java.lang.Object)
    box.put(box.get());
       ^
```

## capture란?
capture#337 of ? 

이 오류가 무엇을 의미할까??

컴파일러는 와일드카드 매개 변수를 만나면(rebox 메서드의 box 파라미터와 같은)

Box<T> 형태에 맞출 수 있는 특정한 T를 생성한다. (의역함)
```
<원래의 문장>

When the compiler encounters a variable with a wildcard in its type, such as the box parameter of rebox(), 

it knows that there must have been some T for which box is a Box<T>. It does not know what type T represents, but it can

create a placeholder for that type to refer to the type that T must be.
```

컴파일러가 와일드카드를 이용해 생성하는 그 특정 T들을 capture라고 한다! 

위 메서드의 경우에, 컴파일러는 "capture#337 of ?" 라는 capture를 생성한 것이다.

```
<참고>

컴파일러는 만나는 모든 ? 마다 독립적인 capture를 생성한다.

예를들어 (Pair<?,?> x, Pair<?,?> y) 라는 매개 변수가 있다면, 4개의 독립적인 capture가  생성된다.

각 ? 에는 연관성이 없기 때문.(연관성이 있으면 같은 capture가 지정되나보다)
```

## 에러의 진짜 의미
위 에러 메세지는 "아래 두 타입이 비교 가능한지 확인 할 수 없기 때문에 put을 호출할 수 없다"는 것을 의미한다.

- put에 전달될 실제 파라미터의 타입 ( get()의 return 타입인 Object )

- formal parameter 타입 ( ?가 변환되는 capture#337 of ? )

? 는 애초에 ? extends Object를 의미하므로 컴파일러는 Object를 반환 타입으로 인식한다.

(이 경우에 더 정확히는 ? extends Object보단 capture#337 of ? extends Object인 것 같다고 '추측'한다.)

결국엔 입력되는 타입과 받는 타입의 호환이 안맞아 실행 불가하다는 것!!

## 정규 타입 매개변수와의 비교

```java
private void reboxWildcard(Box<?> box) {
    Object o = box.get();//무조건 Object 타입으로만 참조 가능
    box.put(o);//capture 형태로 형변환 할 방법이 없기 때문에 put 불가능 -> 컴파일 에러남!!!!!!!!!!!!!
}

private <T> void reboxT(Box<T> box) {
    Object o = box.get();//Object 타입 참조 가능
    box.put((T) o);
        
    T o2 = box.get();//매개변수 타입으로도 참조 가능
    box.put(o2);
}
```

## 결론
결국 와일드카드로 매개 변수를 선언할 경우, get은 얼마든지 할 수 있다. Object로 받아서 쓸 수 있기 때문이다.

하지만 set, put 등은 할 수 없다. capture#337 of ? 타입과 같은 형태로 형변환을 해야 저장할 수 있는데 

저 형태는 실제 호출부가 컴파일되는 시점에 정해지기 때문에(추측) 코드로 어찌 넣을 방법이 없기 때문.

***

반면 정규 타입 매개변수를 사용하면 get은 물론이고 set, put도 할 수 있다.

코드를 작성할 때, T와 같은 저장할 타입을 명확히 알 수 있기 때문

***

메소드를 사용하는 입장에서 바라본다면, 와일드카드를 사용하는 메소드는 

내부에서 null 이외의 객체를 저장할 수 없기 때문에 조금 더 안심(?)하고 사용할 수 있을 듯 하다.

그래서 와일드카드를 사용하는 메소드는 내부에서 객체를 저장할 수 없기 때문에 

public api로 적합하다고 하는 것 같다.

휴 오랜만에 영어문장좀 읽느라 혼쭐났다

# 이해안되거나 말이 안되는 부분이 있으면 과감한 태클 부탁드립니다