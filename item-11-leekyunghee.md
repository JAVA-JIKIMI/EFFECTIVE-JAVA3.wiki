## equals를 재정의하려거든 hashCode 도 재정의하라.
* 하나의 객체가 생성이 되고 인스턴스의 equals의 사용되는 정보가 멤버변수 바뀌지 않아도 hashcode는 몇번을 변경해도 동일하다. 

### 점층적 생성자 패턴
* 필수 매개변수만 받는 생성자
* 필수 매개변수와 선택 매개변수 1개를 받는 생성자
* 선택 매개변수를 2개까지 받는 생성자 형태
* 선택 매개변수를 전부다 받는 생성자로 늘려가는 방식

다음 예제 코드를 살펴보자.

```java 
public class NutritionFacts {
    private final int servingSize; // (ml/1회 제공량) 필수 
    private final int servings;    // (회/총 n회 제공량) 필수
    private final int calories;    // (1회 제공량당)   선택
    private final int fat;         // (g/1회 제공량)   선택
    private final int sodium;      // (mg/1회 제공량)  선택
    private final int carbohydrate;  // (g/1회 제공량) 선택
    
    public NutritionFacts(int servingSize, int servings) {
        this(servingSize, servings, 0);
    }
    
    public NutritionFacts(int servingSize, int servings, int calories) {
        this(servingSize, servings, calories, 0);
    }

    public NutritionFacts(int servingSize, int servings, int calories, int fat) {
        this(servingSize, servings, calories, fat, 0);
    }

    public NutritionFacts(int servingSize, int servings, int calories, int fat, int sodium) {
        this(servingSize, servings, calories, fat, sodium, 0);
    }
    
    public NutritionFacts(int servingSize, int servings, int calories, int fat, int sodium, int carbohydrate) {
         this.servingSize = servingSize;
         this.servings = servings;
         this.calories = calories;         
         this.fat = fat;
         this.sodium = sodium;
         this.carbohydrate = carbohydrate;
    }
}
```
> 이 클래스의 인스턴스를 만들려면 원하는 매개변수를 모두 포함한 생성자 중 가장 짧은 것을 골라 호출하면 된다.

```java
NutritionFacts cocaCola = new NutritionFacts(240, 8,  100, 0, 35,  27);
```
> 보통 이런 생성자는 사용자가 설정하길 원치 않는 매개변수까지 포함하기 쉬움. 
> 개수가 더욱 늘어나거나 설정하기 원치않는 매개변수까지 값을 지정해줘야하는 번거로움이 있다.
> 점층적 생성자 패턴도 쓸 수는 있지만 많아질 경우 클라이어언트 코드를 작성하거나 읽기 어렵다. 

### 자바 빈즈 패턴
* 선택 매개변수가 많을 때 활용할 수 있는 대안
* 매개변수가 없는 생성자로 객체를 만든 후, 세터(setter) 메서드들을 호출해 원하는 매개변수의 값을 설정하는 방식
* 점층적 생성자 패턴보다 코드가 길어지지만 인스턴스를 만들기 쉽고 그 결과 더 읽기 쉬운 코드가 되었다. 

```java
NutritionFacts cocaCola = new NutritionFacts();
cocaChola.setServingSize(240);
cocaCola.setServings(8);
cocaCola.setCalories(100);
cocaCola.setSodium(35);
cocaCola.setCarbohydrate(27);
```
> 자바빈즈 패턴의 단점 
* 객체 하나를 만들려면 메서드를 여러 개 호출해야 하고 객체가 완전히 생성되기 전까지는 일관성(consistency)이 무너진 상태에 놓이게 된다. 
* 클래스를 불변(아이템 17)으로 만들 수 없으며 스레드 안전성을 얻으려면 추가 작업이 필요하다. 

### 빌더 패턴 
* 점층적 생성자 패턴의 안전성과 자바 빈즈 패턴의 가독성을 겸비
* 클라이언트는 필요한 객체를 직접 만드는 대신, 필수 매개변수만으로 생성자(혹은 정적 팩터리)를 호출해 빌더 객체를 얻는다. 
* 빌더 객체가 제공하는 일종의 세터 메서드들로 원하는 선택 매개변수들을 설정한다. 
* 매개변수가 없는 build 메서드를 호출해 드디어 우리에게 필요한 (보통은 불변인) 객체를 얻는다. 
* 빌더는 생성할 클래스 안에 정적 멤버 클래스로 만들어 두는게 보통이다. 

```java
public class NutritionFacts {
   private final int servingSize;
   private final int servings;
   private final int calories;
   private final int fat;
   private final int sodium;
   private final int carbohydrate;

   public static class Builder {
       // 필수 매개변수 
       private final int servingSize;
       private final int servings;
      
       // 선택 매개변수 - 기본값으로 초기화 한다. 
       private int calories = 0;
       private int fat = 0;
       private int sodium = 0;
       private int carbohydrate = 0;

       public Builder(int servingSize, int servings) {
           this.servingSize = servingSize;
           this.servings = servings;
       }
       
       public Builder calories(int val) {
           calories = val;
           return this;
       } 
       public Builder fat(int val) {
           fat = val;
           return this;
       } 
       public Builder sodium(int val) {
           sodium = val;
           return this;
       } 

       public Builder carbohydrate(int val) {
           carbohydrate = val;
           return this;
       }
       
       public NutritionFacts(Builder builder) {
            servingSize = builder.servingSize;
            servings    = builder.servings;
            calories    = builder.calories;
            fat         = builder.fat;
            sodium      = builder.sodium;
            carbohydrate = builder.carbohydrate;

       }


   }

}


}

```

> NutritionFacts 클래스는 불변이며 모든 매개변수의 기본값들을 한곳에 모아뒀다. 
> 빌더의 세터 메서드들은 빌더 자신을 반환하기 때문에 연쇄적으로 호출할 수 있다. 
> 메서드 호출이 흐르듯 연결된다는 뜻의 플루언트 API(fluent API) 혹은 메서드 연쇄(mehod chaining) 

```java 
// 실제 위의 클래스를 사용하는 클라이언트 코드
NutritionFacts cocaCola = new NutritionFacts.Builder(240, 8).calories(100).sodium(35).carbohydrate(27).build();
```

> 빌더 패턴은 스칼라에 있는 명명된 선택적 매개변수를 흉내낸 것 
> 잘못된 매개변수를 최대한 일찍 발견하려면 빌더의 생성자와 메서드에서 입력 매개변수를 검사하고 build 메서드가 호출하는 생성자에서 여러 매개변수에 걸친 불변식을 검사하자. 
> 공격에 대비해 이런 불변식을 보장하려면 빌더로부터 매개변수를 복사한 후  패당 객체 필드들도 검사해야한다. (아이템 50) 
> 매개변수가 잘못되었는지 알려주는 메세지를 담아 IllegalArgumentException을 던지면 된다. 
> 빌더 패턴은 계층적으로 설계된 클래스와 함께 쓰기에 좋다. 
> 각 계층의 클래스에 관련 빌더를 멤버로 정의하자. 추상 클래스는 추상 빌더를, 구체 클래스는 구체 빌더를 갖게 한다. 

```java 
// 계층적으로 설계된 클래스와 잘 어울리는 빌더 패턴
public abstract class Pizza {
    public enum Topping { HAM, MUSHROOM, ONION, PEPPER, SAUSAGE } 
    final Set<Topping> toppings;
    
    abstract static class Builder<T extends Builder<T>> {
        EnumSet<Topping> toppings = EnumSet.noneOf(Topping.class);
        public T addTopping(Topping topping) { 
                addToppings.add(Objects.requireNonNULL(topping));
                return self();
        }   
        // 하위  클래스는 이 메서드를 재정의 하여 "this"를 반환하도록 해야한다.  
        abstract Pizza build();
        protected abstract T self();
    }
    Pizza(Builder<?> builder) {
        toppings = builder.toppings.clone();   // Item 50참조  
    } 
}

```
> Pizza.Builder 클래스는 재귀적 타입 한정(아이템 30)을 이용하는 제네릭 타입이다. 여기에 추상 메서드인 self를 더해 하위 클래스에서는 형변환하지 않고도 메서드 연쇄를 지원할 수 있다.
>  self 타입이 없는 자바를 위한 이 우회 방법을 시뮬레이트한 셀프 타입 관용구라 한다. 

> 생성자로는 누릴 수 없는 사소한 이점으로 빌더를 이용하면 가변인수(varargs) 매개변수를  여러개 사용할 수 있다. 
> 각각을 적절한 메서드로 나눠 선언하면 된다. 
> 메서드를 여러 번 호출하도록 하고  각 호출 때 넘겨진 매개변수들을 하나의 필드로 모을 수도 있다. 
> 빌드 패턴은 빌드 하나로 여러 객체를 순회하면서 만들 수 있고 빌더에 넘기는 매개변수에 따라 다른 객체를 만들 수도 있다. 
> 객체마다 부여되는 일련번호와 같은 특정 필드는 빌더가 알아서 채우도록 할 수도 있다. 

### 빌더 패턴의 단점
* 객체를 만들려면 그에 앞서 빌더부터 만들어야한다. 
* 빌더 생성 비용이 크지는 않지만 성능에 민감한 상황에서는 문제가 될 수있다. 
* 코드가 장황해서 매개변수가 4개는 되어야한다. 

> 핵심 정리 
```
매개변수 중 다수가 필수가 아니거나 같은 타입인 경우 혹은 생성자나 정적 팩터리가 처리해야 할 매개변수가 많다면 빌더 패턴을 선택하는게 낫다.
빌더는 점층적 생성자 보다 클라이언트 코드를 읽기 쉽고 간결하며 자바 빈즈 보다 훨씬 안전하다. 
```