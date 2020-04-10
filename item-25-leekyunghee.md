## 톱 레벨 클래스는 한 파일에 하나만 담으라 
* 한 파일에 여러 클래스가 정의 되어 있을 경우 
* 굳이 여러 톱레벨 클래스를 한 파일에 담고 싶다면 정적 멤버 클래스(아이템 24)를 사용하는 방법을 고민해볼 수 있다. 

```java
// 코드 25-1 두 클래스가 한 파일(Utensil.java)에 정의되었다. - 따라 하지 말 것! (150쪽)
class Utensil {
    static final String NAME = "pan";
}

class Dessert {
    static final String NAME = "cake";
}
```

### 클래스를 두개 써야한다면 이렇게 사용하자 
* 다른 클래스에 딸린 부차적인 클래스라면 정적 멤버 클래스로 만드는쪽이 일반적으로 더 나을 것이다. 
* 읽기 좋고 private으로 선언하면(아이템 15) 접근 범위도 최소로 관리할 수 있기 때문이다. 

```java
// 코드 25-3 톱레벨 클래스들을 정적 멤버 클래스로 바꿔본 모습 (151-152쪽)
public class Test {
    public static void main(String[] args) {
        System.out.println(Utensil.NAME + Dessert.NAME);
    }

    private static class Utensil {
        static final String NAME = "pan";
    }

    private static class Dessert {
        static final String NAME = "cake";
    }
}

```



> 핵심 정리 
```
소스 파일 하나에는 반드시 톱레벨 클래스 (톱레벨 인터페이스 하나만 담자)) 
```
