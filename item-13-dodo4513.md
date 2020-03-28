# 아이템13 clone 재정의는 주의해서 진행하라

## Cloneable 의 문제점

* Cloneable은 복제해도 되는 클래스임을 명시하는 용도의 믹스인 인터페이스지만, 아쉽게도 의도한 목적을 제대로 이루지 못했다. 
가장 큰 문제는 clone 메서드가 선언된 곳이 Cloneable이 아닌 Object이고, 그마저도 protected라는 데 있다. 
그래서 Cloneable을 구현하는 것만으로는 외부 객체에서 clone 메서드를 호출할 수 없다. 
리플렉션(아이템 65)을 사용하면 가능하지만, 100% 성공하는 것도 아니다. 
해당 객체가 접근이 허용된 clone 메서드를 제공한다는 보장이 없기 때문이다.

- - -

* 위와 같은 문제점에도 불구하고 Cloneable 방식은 널리 쓰이고 있어서 잘 알아두는 것이 좋다. 
이번 아이템에서는 clone 메서드를 잘 동작하게끔 해주는 구현 방법과 언제 그렇게 해야 하는지를 알려주고, 가능한 다른 선택지에 관해 논의하겠다.

* 명세에서는 이야기하지 않지만 실무에서 Cloneable을 구현한 클래스는 clone 메서드를 public으로 제공하며, 
사용자는 당연히 복제가 제대로 이뤄지리라 기대한다. **그러나...**

## clone의 허술한 명세

>이 객체의 복사본을 생성해 반환한다. <br/>
>‘복사’의 정확한 뜻은 그 객체를 구현한 클래스에 따라 다를 수 있다. <br/> 
>일반적인 의도는 다음과 같다. <br/>
>어떤 객체 x에 대해 다음 식은 참이다. <br/>
>x.clone() != x <br/>
>또한 다음 식도 참이다. <br/>
>x.clone().getClass() == x.getClass() <br/>
>하지만 이상의 요구를 반드시 만족해야 하는 것은 아니다. <br/>
>한편 다음 식도 일반적으로 참이지만, 역시 필수는 아니다. <br/>
>x.clone().equals(x) <br/>
>관례상, 이 메서드가 반환하는 객체는 super.clone을 호출해 얻어야 한다. <br/> 
>이 클래스와 (Object를 제외한) 모든 상위 클래스가 이 관례를 따른다면 다음 식은 참이다. <br/>
>x.clone().getClass() == x.getClass() <br/>
>관례상, 반환된 객체와 원본 객체는 독립적이어야 한다. <br/> 
>이를 만족하려면 super.clone으로 얻은 객체의 필드 중 하나 이상을 반환 전에 수정해야 할 수도 있다.
  
* 강제성이 없다는 점만 빼면 생성자 연쇄(constructor chaining)와 살짝 비슷한 메커니즘이다. 
즉, clone 메서드가 super.clone이 아닌, 생성자를 호출해 얻은 인스턴스를 반환해도 컴파일러는 불평하지 않을 것이다.
* 하지만 이 클래스의 하위 클래스에서 super.clone을 호출한다면 잘못된 클래스의 객체가 만들어져,
  결국 하위 클래스의 clone 메서드가 제대로 동작하지 않게 된다.

## clone 구현하기

### 간단한 케이스

```java
@Override public PhoneNumber clone() {
    try {
        return (PhoneNumber) super.clone();
    } catch (CloneNotSupportedException e) {
        throw new AssertionError(); // 일어날 수 없는 일이다.
    }
}
```

* 가변 상태를 참조하지 않는 클래스용 clone 메서드는 위와 같이 심플하다.

### 가변 상태가 있는 케이스

```java
class Stack {
    private Object[] elements;
    private int size = 0;
    private static final int DEFAULT_INITIAL_CAPACITY = 16;

    public Stack() {
        this.elements = new Object[DEFAULT_INITIAL_CAPACITY];
    }

    public void push(Object e) {
        ensureCapacity();
        elements[size++] = e;
    }

    public Object pop() {
        if (size == 0) {
            throw new EmptyStackException();
        }
        Object result = elements[--size];
        elements[size] = null; // 다 쓴 참조 해제
        return result;
    }

    // 가변 상태를 참조하지 않는 클래스용 clone 메서드
    @Override
    public Stack clone() {
        try {
            return (Stack) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new AssertionError();
        }
    }

    private void ensureCapacity() {
        if (elements.length == size) {
            elements = Arrays.copyOf(elements, 2 * size + 1);
        }
    }
}
```

1. 이 클래스를 복제할 수 있도록 만들어보자. 
2. clone 메서드가 단순히 super.clone의 결과를 그대로 반환한다면 어떻게 될까? 
반환된 Stack 인스턴스의 size 필드는 올바른 값을 갖겠지만, elements 필드는 원본 Stack 인스턴스와 똑같은 배열을 참조할 것이다. 
3. 원본이나 복제본 중 하나를 수정하면 다른 하나도 수정되어 불변식을 해친다는 이야기다. 따라서 프로그램이 이상하게 동작하거나 NullPointerException을 던질 것이다.

```java
// 가변 상태를 참조하는 클래스용 clone 메서드
@Override
public Stack clone() {
    try {
        Stack result = (Stack) super.clone();
        result.elements = elements.clone();
        return result;
    } catch (CloneNotSupportedException e) {
        throw new AssertionError();
    }
}
```

* Stack 클래스의 하나뿐인 생성자를 호출한다면 이러한 상황은 절대 일어나지 않는다. 
clone 메서드는 사실상 생성자와 같은 효과를 낸다. 
`즉, clone은 원본 객체에 아무런 해를 끼치지 않는 동시에 복제된 객체의 불변식을 보장해야 한다.` 
그래서 Stack의 clone 메서드는 제대로 동작하려면 스택 내부 정보를 복사해야 하는데, 
가장 쉬운 방법은 elements 배열의 clone을 재귀적으로 호출해 주는 것이다.
  
## 이 모든 작업이 꼭 필요 할까... -> 복사 생성자와 복사 팩터리

```java
// 복사 생성자
public Yum(Yum yum) { ... };

// 복사 팩터리
public static Yum newInstance(Yum yum) { ... };
```  
  
* 다행히도 이처럼 복잡한 경우는 드물다. 
Cloneable을 이미 구현한 클래스를 확장한다면 어쩔 수 없이 clone을 잘 작동하도록 구현해야 한다. 
그렇지 않은 상황에서는 복사 생성자와 복사 팩터리라는 더 나은 객체 복사 방식을 제공할 수 있다.
  
## 핵심정리

>Cloneable이 몰고 온 모든 문제를 되짚어봤을 때, 새로운 인터페이스를 만들 때는 절대 Cloneable을 확장해서는 안 되며, 새로운 클래스도 이를 구현해서는 안 된다. </br> 
>final 클래스라면 Cloneable을 구현해도 위험이 크지 않지만, 성능 최적화 관점에서 검토한 후 별다른 문제가 없을 때만 드물게 허용해야 한다. </br>
>기본 원칙은 `복제 기능은 생성자와 팩터리를 이용하는 게 최고`라는 것이다. </br>
>단, 배열만은 clone 메서드 방식이 가장 깔끔한, 이 규칙의 합당한 예외라 할 수 있다.