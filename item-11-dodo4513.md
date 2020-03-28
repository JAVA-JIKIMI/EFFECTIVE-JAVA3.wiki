# 아이템11 equals를 재정의하려거든 hashCode도 재정의하라

* equals를 재정의한 클래스 모두에서 hashCode도 재정의해야 한다. 
**그렇지 않으면 hashCode 일반 규약을 어기게 되어 해당 클래스의 인스턴스를 HashMap 이나 HashSet 같은 컬렉션의 원소로 사용할 때 문제를 일으킬 것이다.**

## Object 명세

>equals 비교에 사용되는 정보가 변경되지 않았다면, 애플리케이션이 실행되는 동안 그 객체의 hashCode 메서드는 몇 번을 호출해도 일관되게 항상 같은 값을 반환해야 한다. </br>
>단, 애플리케이션을 다시 실행한다면 이 값이 달라져도 상관없다. </br>
>equals(Object)가 두 객체를 같다고 판단했다면, 두 객체의 hashCode는 똑같은 값을 반환해야 한다. </br>
>equals(Object)가 두 객체를 다르다고 판단했더라도, 두 객체의 hashCode가 서로 다른 값을 반환할 필요는 없다. </br> 
>단, 다른 객체에 대해서는 다른 값을 반환해야 해시테이블의 성능이 좋아진다.

* `hashCode 재정의를 잘못했을 때 크게 문제가 되는 조항은 두 번째다. 
즉, 논리적으로 같은 객체는 같은 해시코드를 반환해야 한다.`

## 최악의 해시 코드

```java
@Override public int hashCode() { return 42; }
```

* Object 명세의 2번째 조항은 만족한다. 
**모든 객체가 해시테이블의 버킷 하나에 담겨 마치 연결 리스트(linked list)처럼 동작한다.** 
그 결과 평균 수행 시간이 O(1)인 해시테이블이 O(n)으로 느려져서, 객체가 많아지면 도저히 쓸 수 없게 된다.

## 전형적인 해시 코드

```java
@Override public int hashCode() {
    int result = Short.hashCode(areaCode);
    result = 31 * result + Short.hashCode(prefix);
    result = 31 * result + Short.hashCode(lineNum);
    return result;
}
```

* **좋은 해시 함수라면 서로 다른 인스턴스에 다른 해시코드를 반환한다.** 
이것이 바로 hashCode의 세 번째 규약이 요구하는 속성이다. 
이상적인 해시 함수는 주어진 (서로 다른) 인스턴스들을 32비트 정수 범위에 균일하게 분배해야 한다.


## 해시 코드 작성 팁

```java
@Override public int hashCode() {
    return Objects.hash(lineNum, prefix, areaCode);
}
```
1. 한줄짜리 해시 코드. 성능이 약간 아쉽지만 쓸만 하다.
2. 클래스가 불변이고 해시코드를 계산하는 비용이 크다면, 
매번 새로 계산하기보다는 캐싱하는 방식을 고려해야 한다.
3. 성능을 높인답시고 해시코드를 계산할 때 핵심 필드를 생략해서는 안 된다. 
해싱은 빨라지겠지만 충돌이 발생해 해시 테이블의 성능을 저하시킬 수 있다.
4. hashCode가 반환하는 값의 생성 규칙을 API 사용자에게 자세히 공표하지 말자. 
그래야 클라이언트가 이 값에 의지하지 않게 되고, 추후에 계산 방식을 바꿀 수도 있다.


## 핵심정리

>equals를 재정의할 때는 hashCode도 반드시 재정의해야 한다. <br/> 
>그렇지 않으면 프로그램이 제대로 동작하지 않을 것이다. <br/>
>재정의한 hashCode는 Object의 API 문서에 기술된 일반 규약을 따라야 하며, 서로 다른 인스턴스라면 되도록 해시코드도 서로 다르게 구현해야 한다. 
