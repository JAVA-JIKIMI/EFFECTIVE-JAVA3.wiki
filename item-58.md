## 전통적인 for 문보다는 for-each 문을 사용하라
### 다음과 같은 for문을 사용할 경우 문제점
```java
// 컬렉션 순회 
for (Iterator<Element> i = c.iterator(); i.hasNext(); ) {
    Element e = i.next();
}

// 전통적인 for문 배열 순회 
for (int i = 0;  i  < a.length; i++) {
     // a[i] 로 무언가를 한다. 
}
```
* 반복자와 인덱스 변수는 모두 코드를 지저분하게 할 뿐 우리에게 필요한건 원소들 뿐이다.   
* 잘못된 변수를 사용했을 때 컴파일러가 잡아주리라는 보장도 없다.
* 컬렉션이냐 배열이냐에 따라 코드 형태가 상당히 달라지므로 주의해야 한다. 

### for-each 문을 사용하면 모두 해결 
```java
// for-each 
향상된 for문 (enhanced for statement)  
for (Element e : elements) {
    // e로 무언가를 한다. 
}
``` 
* 반복자와 인덱스 변수를 사용하지 않으니 코드가 깔끔해지고 오류가 날 일도 없다. 
* 콜론(:)은 "안의(in)" 라고 읽는다. 
* "elements 안의 각 원소 e에 대해" 라고 읽는다. 
* 반복 대상이 컬렉션이든 배열이든 for-each문을 사용해도 속도를 그대로 이다. 컬렉션을 중첩해 순회해야 한다면 for-each 문의 이점이 더욱 커진다.  

### 반복문 중첩시 흔히 저지르는 실수
```java
import java.util.*;

public class Card {
    private final Suit suit;
    private final Rank rank;

    // 버그를 찾아보자.
    enum Suit { CLUB, DIAMOND, HEART, SPADE }
    enum Rank { ACE, DEUCE, THREE, FOUR, FIVE, SIX, SEVEN, EIGHT,
        NINE, TEN, JACK, QUEEN, KING }

    static Collection<Suit> suits = Arrays.asList(Suit.values());
    static Collection<Rank> ranks = Arrays.asList(Rank.values());

    Card(Suit suit, Rank rank ) {
        this.suit = suit;
        this.rank = rank;
    }

    public static void main(String[] args) {
        List<Card> deck = new ArrayList<>();
        
        for (Iterator<Suit> i = suits.iterator(); i.hasNext(); )
            for (Iterator<Rank> j = ranks.iterator(); j.hasNext(); )
                deck.add(new Card(i.next(), j.next()));
    }
}
```
* 문제점은 바깥 컬렉션(suits)의 반복자에서 next 메서드가 너무 많이 불린다는 것이다. 
* i.next()는 숫자(Suit) 하나당 한번씩 불리고 있다. 그래서 숫자가 바닥나면 반복문에서 NoSuchElementException을 던진다. 
* 바깥 컬렉션의 크기가 안쪽 컬렉션 크기의 배수라면 (같은 컬렉션일 때) 이 반복문은 예외를 던지지 않고 종료한다. 

### 해결방법 
        // 코드 58-7 컬렉션이나 배열의 중첩 반복을 위한 권장 관용구 (349쪽)
     for (Suit suit : suits)
         for (Rank rank : ranks)
            deck.add(new Card(suit, rank));

### for-each를 사용할 수 없는 상황 3가지 
* 파괴적인 필터링 - 컬렉션을 순회하면서 선택된 원소를 제거해야 한다면 remove 메서드를 호출해야 한다. 자바 8부터는 removeIf 메서드를 사용해 컬렉션을 명시적으로 순회하는 일을 피할 수 있다. 
* 변형 - 리스트나 배열을 순회하면서 그 원소의 값 일부 혹은 전체를 교체해야 한다면 리스트의 반복자나 배열의 인덱스를 사용해야한다. 
* 병렬 반복 - 여러 컬렉션을 병렬로 순회해야 한다면 각각의 반복자와 인덱스 변수를 사용해 엄격하고 명시적으로 제어해야 한다. (코드 58-4 예시)
> 3가지 상황 중 하나에 속할 때는 일반적으로 for문을 사용하되 문제들을 경계하자. 

### foreach문은 컬렉션과 배열은 물론 Iterable 인터페이스를 구현한 객체라면 무엇이든 순회할 수 있다.  
```java
public interface Iterable<E> {
   // 이 객체의 원소들을 순회하는 반복자를 반환한다. 
   Iterator<E> iterator();
}

```
* Iterable을 처음부터 직접 구현하기는 까다롭지만 원소들의 묶음을 표현하는 타입을 작성해야 한다면 Iterable을 구현하는 쪽으로 고민해보기 바란다. 
> Iterable을 구현해두면 그 타입을 사용하는 프로그래머가 for-each 문을 사용할 때마다 감사해할 것이다. 


> 핵심 정리 
```
for문 보다 for-each 문이 명료하고 버그를 예방해준다. 
```
