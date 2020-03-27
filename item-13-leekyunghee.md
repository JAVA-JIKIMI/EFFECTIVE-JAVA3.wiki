## Clone 재정의는 주의해서 진행하라 
* 복제해도 되는 클래스임을 명시하는 용도의 믹스인 인터페이스 
* clone 메서드가 선언된 곳이 Cloneable이 아닌 Object이고 그마저도 protected 라는 데 있다. 
* 그래서 Cloneable을 구현하는 것만으로는 외부 객체에서 clone 메서드를 호출할 수 없다. 
> 리플렉션을 사용하면 가능하지만 100% 성공하는 것은 아님 

### Cloneable 인터페이스 
* Object의 protected 메서드인 clone의 동작 방식을 결정한다 
* Cloneable을 구현한 클래스의 인스턴스에서 clone을 호출하면 그 객체의 필드들을 하나하나 복사한 객체를 반환하며 그렇지 않은 클래스의 인스턴스에서 호출하면 CloneNotSupportedException을 던진다. 
  

> 핵심 정리 
```
clone 재정의 주의 
```