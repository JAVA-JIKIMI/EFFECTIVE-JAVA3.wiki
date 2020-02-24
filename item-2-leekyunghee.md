## 생성자에 매개변수가 많다면 빌더를 고려하라
* 정적 팩토리와 생성자에는 선택적 매개변수가 많을 때 적절히 대응하기 어렵다는 제약이 있다. 

### 점층적 생성자 패턴
* 필수 매개변수만 받는 생성자
* 필수 매개변수와 선택 매개변수 1개를 받는 생성자
* 선택 매개변수를 2개까지 받는 생성자 형태
* 선택 매개변수를 전부다 받는 생성자로 늘려가는 방식이다. 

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
> NutritionFacts cocaCola = new NutritionFacts(240, 8,  100, 0, 35,  27);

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

> 핵심 정리 
```
매개변수 중 다수가 필수가 아니거나 같은 타입인 경우 혹은 생성자나 정적 팩터리가 처리해야 할 매개변수가 많다면 빌더 패턴을 선택하는게 낫다.
빌더는 점층적 생성자 보다 클라이언트 코드를 읽기 쉽고 간결하며 자바 빈즈 보다 훨씬 안전하다. 
```