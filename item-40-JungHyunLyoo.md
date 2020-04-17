## @Override 애너테이션을 일관되게 사용하라

자바가 기본으로 제공하는 애너테이션 중 보통의 프로그래머에게 가장 중요한 것은 @Override일 것이다.

이 애너테이션은 다중정의(overload)가 아닌 재정의(override)라는 것을 컴파일러에게 명확히 전달한다.

이 애너테이션을 사용하면 위 두 개념을 혼동(?)하여 사용하는 경우를 방지할 수 있다.

```java
package effectivejava.chapter6.item40;
import java.util.*;

public class Bigram {
    private final char first;
    private final char second;

    public Bigram(char first, char second) {
        this.first  = first;
        this.second = second;
    }

    public boolean equals(Bigram b) {
        return b.first == first && b.second == second;
    }

    public int hashCode() {
        return 31 * first + second;
    }

    public static void main(String[] args) {
        Set<Bigram> s = new HashSet<>();
        for (int i = 0; i < 10; i++)
            for (char ch = 'a'; ch <= 'z'; ch++)
                s.add(new Bigram(ch, ch));
        System.out.println(s.size());
    }
}
```

상위 클래스의 메서드를 재정의하려는 모든 메서드에 @Override 애너테이션을 달자!

사실 구체 클래스에서 상위 클래스의 추상 메서드를 재정의할 때는 굳이 달지 않아도 된다.(컴파일러가 체크해주기 때문)

그래도 달아서 나쁠건 없다! 오히려 가독성이 높아질 수 있다.