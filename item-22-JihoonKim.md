## [item22] 인터페이스는 타입을 정의하는 용도로만 사용하라

### 인터페이스
- 자신을 구현한 클래스의 instance를 참조할 수 있는 타입 역할
- '클래스가 어떤 인터페이스를 구현한다는 것'은 '자신의 instance로 뭘 할 수 있는지에 대해 클래스가 클라이언트에 얘기해주는 것'
---
### 상수 인터페이스 안티 패턴
#### 상수 인터페이스
- 메서드 없이, static final 필드로만 이루어진 인터페이스
- 정규화된 이름(qualified name)을 피하고자 구현하곤 함
```java
public interface PhysicalConstants {
	static final double AVOGADROS_NUMBER   = 6.022_140_857e23; // [1], [2]
	static final double BOLTZMANN_CONSTANT = 1.380_648_52e-23; 
	static final double ELECTRON_MASS      = 9.109_383_56e-31;
}
```
[1] : interface의 field는 public static final이 default이다. ([jLS-9](https://docs.oracle.com/javase/specs/jls/se7/html/jls-9.html#jls-9.3))  
[2] : 숫자 사이의 밑줄('_')은 아무런 영향을 주지 않고 가독성을 높인다.
- java 7에 추가  
- 숫자 끝에 사용 불가  
- [guide 문서](https://docs.oracle.com/javase/7/docs/technotes/guides/language/underscores-literals.html)

#### 단점
- 클래스 내부에서 사용하는 상수 : 외부 인터페이스가 아닌 내부 구현에 해당 -> 상수 인터페이스는 내부 구현을 클래스의 API로 노출하는 행위<br>
코드가 내부 구현에 해당하는 이 상수들에 종속되게 한다.  
- **바이너리 호환성**[<sup>1</sup>](#1)을 위해 안 쓰더라도 상수를 계속 구현하고 있어야 한다.
- final이 아닌 클래스가 상수 인터페이스를 구현한다면 모든 하위 클래스의 이름공간이 그 인터페이스가 정의한 상수들로 오염되어 버린다.

#### 상수 인터페이스 예     
- [java.io.ObjectStreamConstants](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/io/ObjectStreamConstants.html)
---
### '상수 공개' 목적의 해결 방법
- 특정 클래스나 인터페이스와 강하게 연관된 상수라면 그 클래스나 인터페이스 자체에 추가
	- ex> Integer와 Double의 MIN_VALUE, MAX_VALUE
- 열거 타입([item34](https://github.com/JAVA-JIKIMI/EFFECTIVE-JAVA3/wiki/item-34))
- 인스턴스화할 수 없는 유틸리티 클래스([item4](https://github.com/JAVA-JIKIMI/EFFECTIVE-JAVA3/wiki/item-4))
 

```java
import package effectivejava.chapter4.item22.constantutilityclass.PhysicalConstants.*; // [1]
// package effectivejava.chapter4.item22.constantutilityclass;

public class PhysicalConstants {
	private PyysicalConstants(){} // 인스턴스화 방지
	
	public static final double AVOGADROS_NUMBER   = 6.022_140_857e23;
	public static final double BOLTZMANN_CONSTANT = 1.380_648_52e-23;
	public static final double ELECTRON_MASS      = 9.109_383_56e-31;
}
```
[1] : 정적 임포트(static import)를 통한 클래스 이름 생략 가능  
(PhysicalConstants.AVOGADROS_NUMBER -> AVOGADROS_NUMBER)

---
### 요약  
인터페이스는 타입을 정의하는 용도로만 사용해야 한다. 상수 공개용 수단으로 사용하지 말자. 

--- 
### footnotes
1. 바이너리 호환성(binary compatibility)
- 클래스의 내용을 변경해도, 사용하는 쪽에서 recompile을 할 필요가 없는 것이다.
  - ex> public, protected 메서드의 삭제 또는 rename을 하면 바이너리 호환성이 깨진다.
- 바이너리 호환성을 깨지 않고 클래스의 멤버(필드, 메서드)의 삭제 혹은 이름 변경이 가능한 이유는 외부에서 사용할 수 없는 것들이기 때문
- [jLS-13](https://docs.oracle.com/javase/specs/jls/se7/html/jls-13.html)
- [stackoverflow - 바이너리 호환성](https://stackoverflow.com/questions/14973380/what-is-binary-compatibility-in-java)
<a class="anchor" id="1"></a>

---
### 질문
- '정규화된 이름을 피한다'의 의미
  - 동일한 이름의 메서드가 여러 개 있을 때, 단 하나의 메서드만을 선택하기 위해 메서드 앞에 부가적으로 class 이름을 적는거?
- 바이너리 호환성에서 recompile에 대해 언급하고 있는데, .class 파일을 의미?
