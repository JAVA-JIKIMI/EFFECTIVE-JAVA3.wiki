## equals는 일반 규약을 지켜 재정의하라
- equals 메서드는 Object의 정보들에 대해 동등성을 비교하는 목적으로 사용한다.

- equals 메서드를 잘못 작성하면 잘못된 결과를 만들 수 있다.

### equals를 재정의하지 않는 경우
-- 각 인스턴스가 본질적으로 고유하다
   : 값이 아닌 동작을 개체로 표현하는 경우 (ex. Thread)

-- 논리적 동치성(p->q, ~q->~p)을 확인 할 필요가 없다
   : 클라이언트가 원치 않거나 애초에 필요치 않다고 판단 할 수 있다(기본 equals로 해결).

-- 상위클래스에서 재정의한 equals가 하위 클래스에도 적용된다.
   : set, Map, List의 경우 Abstract(Type)의 equals를 쓴다.
-- 클래스가 private, package-private여서 equals를 호출할 일이 없는 경우
-- 싱글턴을 보장하는 클래스(인스턴스 통제 클래스, Enum(열거타입))인 경우- 객체 간 동등성, 동일성이 보장된다.

### equals를 재정의하는 경우 일반 규약

- 반사성
null이 아닌 모든 참조 값 x에 대해 x.equals(x)를 만족해야한다.
자기 자식과 비교했을 때 같아야 한다.

- 대칭성
null이 아닌 모든 참조 값 x,y에 대해 x.equals(y)가 true 이면 y.equals(x) true를 만족해야한다.
```java
public final class CaseInsensitiveString {
  private final String s;

  public CaseInsensitiveString(String s) {
    this.s = Objects.requireNonNull(s);
  }

  @Override
  public boolean equals(Object o) {
    if(o instanceof CaseInsensitiveString) {
      return s.equalsIgnoreCase(((CaseInsensitiveString) o).s);
    }

    if(o instanceof String) { //한 방향으로만 작동!!
      return s.equalsIgnoreCase((String) o);
    }
    return false;
  }
}
```
- 위 코드 실행시 x.equals(y)는 true이지만 y.equals(x)는 false로 대칭성을 위반한다.
- String 클래스에서는 CaseInsentiveString 클래스를 모른다.


```java
@Override
public boolean equals(Object o) {
  return o instanceof CaseInsensitiveString && ((CaseInsensitiveString) o).s.equalsIgnoreCase(s);
}
```

추이성
null이 아닌 모든 참조 값 x,y,z에 대해 x.equals(y)가 true이고, y.equals(z)가 true이면 x.equals(z)도 true를 만족해야 한다.

예시) Point클래스와 ColorPoint클래스(ColorPoint는 Point클래스를 상속한 클래스이다.)
```java
class Point {
  private final int x;
  private final int y;

  public Point(int x, int y) {
    this.x = x;
    this.y = y;
  }

  @Override
  public boolean equals(Object o) {
    if(!(o instanceof Point)) return false;
    Point p = (Point) o;
    return this.x == p.x && this.y == p.y;
  }
}
//equals 메서드를 그대로 두면 색상 정보는 무시한 채 비교를 한다.
//color 정보를 놓치니 받아 들일 수 없다.

class ColorPoint extends Point {
  
  private final Color color;

  @Override
  public ColorPoint(int x, int y, Color color) {
    super(x,y);
    this.color = color;
  }
}

```

- 대칭성 위배 코드
```java
class ColorPoint extends Point {
  
  private final Color color;

  @Override
  public boolean equals(Object o) {
    if(!(o instanceof ColorPoint)) return false;
    
    return super.equals(o) && this.color == ((ColorPoint) o).color;
  }
}
```
- Point를 ColorPoint에 비교한 결과와 ColorPoint를 Point와 비교한 결과가 다를 수 있다.
- Point의 equals는 색상을 무시한다.
- ColorPoint의 equals는 입력 매개변수와 클래스 종류가 다르다며 매번 false를 반환한다.

```java

Point p = new Point(1,2);
ColorPoint cp = new ColorPoint(1, 2, Color.RED);

System.out.println(p.equals(cp)); //true
System.out.println(cp.equals(p)); //false
```



