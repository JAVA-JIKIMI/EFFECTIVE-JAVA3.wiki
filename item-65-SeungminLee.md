> Effective Java 3e 아이템 65를 요약한 내용입니다.

리플랙션(java.lang.reflect)를 이용하면 컴파일 타임에 알 수 없는 임의의 클래스까지 접근을 할 수 있다. `생성자`와 `메서드`를 가져올 수 있으며 `맴버 이름`, `필드 타입`도 가져올 수 있다. 
가져오는 것 뿐만 아니라 <u>생성자, 메서드, 필드를 실제로 이용할 수 있다.</u> 예를 들어 `Method.invoke()`를 이용해서 블러들인 메소드를 사용할 수 있다.

```java
 TestClass testClass = new TestClass(); // TestClass 안에 testClassMethod가 있다고 가정 
    Class reClass = testClass.getClass();
    Method[] m = reClass.getDeclaredMethods();
    for (int i = 0 ; i < m.length ; i++) {
        if (m.getName().compareTo("testClassMethod") == 0 &&
            m.getParameterTypes().length == 1) {
            Object[] param = new Object[] {"인자값" };
            m.invoke(testClass, param); //arg1: 메소드를 호출할 객체, arg2: 호출할 메소드에 전달할 파라메터
        }
    }
```

### 편리한 리플렉션의 단점 ###
* <strong>컴파일타임 타입 검사가 주는 이점을 하나도 누릴 수 없다.</strong>  
 &nbsp;&nbsp;&nbsp; 존재하지 않는 클래스, 메소드를 호출해도 컴파일타임 검사에서는 발견하지 못해 런타임 오류가 발생한다.  
* <strong>리플렉션을 이용하면 코드가 지저분하고 장황해진다</strong>  
* <strong>성능이 떨어진다</strong>  
&nbsp;&nbsp;&nbsp; 리플렉션을 이용한 메소드 호출은 일반 메소드 호출보다 훨씬 느리다. 매개변수가 없이 int를 반환하는 메소드도 리플렉션을 이용하면 11배나 느려졌다.  

```
리플렉션을 써야하는 복잡한 어플리케이션 (ex 코드 분석 도구, 의존관계 주입 프레임워크)에서 리플렉션이 쓰이기는 하나  
점차 사용을 줄요가는 추세이다. 리플렉션은 아주 제한된 형태로만 사용해야 그 단점을 피하고 이점만 취할 수 있다.
```

### 리플렉션은 인스턴스 생성에만 사용하고, 만든 인스턴스는 인터페이스나 상위 클래스로 참조해 사용하라. ###

```java
 public static void main(String[] args) {


    // 클래스 이름을 Class 객체로 변환
    Class<? extends Set<String>> cl = null;
    try {
      cl = (Class<? extends Set<String>>)  // 비검사 형변환!
          Class.forName("java.util.HashSet");
    } catch (ClassNotFoundException e) {
      fatalError("클래스를 찾을 수 없습니다.");
    }

    // 생성자를 얻는다.
    Constructor<? extends Set<String>> cons = null;
    try {
      cons = cl.getDeclaredConstructor();
    } catch (NoSuchMethodException e) {
      fatalError("매개변수 없는 생성자를 찾을 수 없습니다.");
    }

    // 집합의 인스턴스를 만든다.
    Set<String> s = null;
    try {
      s = cons.newInstance();
    } catch (IllegalAccessException e) {
      fatalError("생성자에 접근할 수 없습니다.");
    } catch (InstantiationException e) {
      fatalError("클래스를 인스턴스화할 수 없습니다.");
    } catch (InvocationTargetException e) {
      fatalError("생성자가 예외를 던졌습니다: " + e.getCause());
    } catch (ClassCastException e) {
      fatalError("Set을 구현하지 않은 클래스입니다.");
    }

    // 생성한 집합을 사용한다.
    s.addAll(Arrays.asList("a","b","c").subList(1, 3));
    System.out.println(s);
  }

  private static void fatalError(String msg) {
    System.err.println(msg);
    System.exit(1);
  }
}
```