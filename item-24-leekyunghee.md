# 아이템 24 멤버 클래스는 되도록 static으로 만들라  

* 중첩 클래스는 다른 클래스 안에 정의된 클래스
* 중첩 클래스는 자신을 감싼 바깥 클래스에서만 쓰여야 하며, 그 외의 쓰임새가 있다면 톱 레벨 크래스로 만들어야 한다.
* 중첩 클래스의 종류
1. 정적 멤버 클래스
2. (비정적) 멤버 클래스 
3. 익명 클래스
4. 지역 클래스 
> 이 중 정적 멤버 클래스를 제외한 나머지는 내부 클래스에 해당한다. 

#### 내부클래스 (Inner Class)
* 내부 클래스로서 일반클래스 내부에 생성된다. Non-Static Nested Class 라고도 불린다.
* 밖에 있는 클래스는 내부클래스를 멤버변수처럼 사용할 수 있다. 사용하려면 new로 인스턴스를 만들어야한다.
* 내부 클래스는 자신의 밖에 있는 클래스의 자원을 직접 사용할 수 있다.

```java
모양새
class Outer {
    변수;
    메소드;

    public class Inner {

    }
}
```

```java
객체 생성
Outer 객체1 = new Outer();
Outer.Inner 객체2 = 객체1.new Inner();
```

![중첩클래스 종류](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile5.uf.tistory.com%2Fimage%2F99DA873B5AC20B79183F1C) 

### 정적 멤버 클래스

* 정적 멤버 클래스는 다른 클래스 안에 선언되고 바깥 클래스의 private 멤버에도 접근할 수 있다는 점만 제외하고는 일반 클래스와 똑같다. 
* 정적 멤버 클래스는 흔히 바깥 클래스와 `함께` 쓰일 때만 유용한 **public 도우미 클래스로 쓰인다.**

#### 정적 멤버 클래스는 바깥 클래스(private 까지도)의 모든 멤버에 접근할 수 있다.

> 바깥 클래스 객체에 접근할 필요가 없는 멤버 클래스를 정의할 때는 항상 선언문 앞에 static을 붙여서 비-정적 멤버 클래스 대신 정적 멤버 클래스로 만들자

> 내부 클래스를 static으로 선언하는 것은 '정적멤버 클래스'로 바깥 클래스 객체를 쓸때만 내부 클래스 객체를 만들 수 있는 것이기 때문에 

* 바깥 클래스를 호출한 뒤 내부 클래스를 호출하는 구조에서 굳이 매번 내부 클래스를 만들 필요가 있는지 static으로 만들어 메모리에 적재시켜 공간과 시간을 절약하자 라는 의미

```

### 비정적 멤버 클래스

* 비정적 멤버 클래스의 인스턴스는 바깥 클래스의 인스턴스와 `암묵적`으로 연결된다. 

* 비정적 멤버 클래스의 인스턴스 메서드에서 정규화된 `this`를 사용해 바깥 인스턴스의 메서드를 호출하거나 `바깥 인스턴스의 참조`를 가져올 수 있다. 

* 정규화된 this란 `클래스명.this` 형태로 바깥 클래스의 이름을 명시하는 용법을 말한다.

* 비정적 멤버 클래스의 인스턴스와 바깥 인스턴스 사이의 관계는 멤버 클래스가 `인스턴스화`될 때 확립 되며, 더 이상 변경할 수 없다.

* 비정적 멤버 클래스는 `어댑터`를 정의할 때 자주 쓰인다. **즉, 어떤 클래스의 인스턴스를 감싸 마치 다른 클래스의 인스턴스처럼 보이게 하는 뷰로 사용하는 것이다.** 
* 비슷하게, `Set`과 `List` 같은 다른 컬렉션 인터페이스 구현 들도 자신의 반복자를 구현할 때 비정적 멤버 클래스를 주로 사용한다.

```java
public class MySet<E> extends AbstractSet<E> {
    ... // 생략

    @Override 
    public Iterator<E> iterator() {
        return new MyIterator();
    }

    private class MyIterator implements Iterator<E> {
    ...
    }
}
```

#### **멤버 클래스에서 바깥 인스턴스에 접근할 일이 없다면 무조건 `static`을 붙여서 정적 멤버 클래스로 만들자.** 
#### `static`을 생략하면 바깥 인스턴스로의 `숨은 외부 참조`를 갖게 된다. 그러면 `가비지 컬렉션`이 바깥 클래스의 인스턴스를 수거하지 못하는 `메모리 누수`가 생길 수 있다는 점이다.

### 익명 클래스

* `익명 클래스`는 바깥 클래스의 멤버도 아니다. 멤버와 달리, 쓰이는 시점에 `선언`과 동시에 `인스턴스`가 만들어진다. 
* 오직 `비정적인 문맥`에서 사용될 때만 바깥 클래스의 인스턴스를 참조할 수 있다. `정적 문맥`에서라도 상수 변수 이외의 정적 멤버는 가질 수 없다. 
* 즉, `상수 표현`을 위해 초기화 된 `final` 기본 타입과 문자열 필드만 가질 수 있다.

```java
interface Inter {
    public void hi();
}

class Anony {
    public void f() {
        System.out.println("Anony.f() 호출.");
    }
}

public class Test {
    private Integer number;

    public void nonStaticMethod(){
        Inter ob2 = new Inter() {
            public void hi() {
                System.out.println("비 정적문맥 메소드 호출" + number);
            }
        };
    }

    public static void staticMethod() {
        Inter ob2 = new Inter() {
            Integer number2 = 1;
            public void hi() {
                System.out.println("정적문맥 메소드 호출" + number); // comile Error
            }
        };
    }

    public static void main(String[] args) throws Exception {
        //Inter ob1 = new Inter(); //Compile Error!!!
        Inter ob2 = new Inter() {
            public void hi() {
                System.out.println("안녕하십니까?");
            }
        };

        ob2.hi();

        Anony a1 = new Anony();
        Anony a2 = new Anony() {
            public void f() {
                System.out.println("이히힛.");
            }
        };

        a1.f();
        a2.f();
    }
}
```

[Reference]

[빨간색 코딩](https://sjh836.tistory.com/145)
