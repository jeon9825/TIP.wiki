## 큰 정수를 표현하기 위한 JAVA API : BigInteger 클래스

int 타입(32bit signed 2's complement representation)의 최소/최대 범위는   
**-2,147,483,648 ≤ Integer ≤ +2,147,483,647**   
로써, 팩토리얼을 계산할 경우 약 12! 까지는 올바른 결과를 구할 수 있으나 13! 부터는 overflow로 인해 정확한 결과를 얻을 수 없습니다.   

### BigInteger 클래스
BigInteger는 임의 자리의 정수를 표현하는 클래스로 String처럼 immutable 속성을 가지고 있습니다. 그리고 int 타입과 마찬가지로 사칙연산자를 메서드 형태로 제공하며, 유용한 수학적 메서드들도 함께 사용할 수 있습니다.   


#### 1. 객체 생성   
BigInteger 객체를 생성하는 방법은 크게 세 가지로 분류할 수 있습니다.   
- 미리 정의된 상수 객체
- 생성자
- 팩토리 메서드

팩토리얼 코드에서 result 참조변수를 초기화 할 때 사용한 ONE 객체가 미리 정의된 상수 중 하나로 정수 1에 해당하고, 그 외 0과 10에 해당하는 ZERO, TEN이 있습니다.
```java
BigInteger zero = BigInteger.ZERO;  
BigInteger one = BigInteger.ONE;
BigInteger ten = BigInteger.TEN;
```
BigInteger 클래스에는 정수(int)를 인자로 하는 생성자가 없습니다. 이유는 아마도 int 타입으로 표현할 수 있는 수의 크기가 제한적이기 때문일 것입니다. 대신 위 예처럼 문자열 형태의 수를 인자로 하는 생성자는 있습니다.
```java
BigInteger seven = new BigInteger("7");
```

마지막 객체생성 방법은 팩토리 메서드 valueOf()를 이용하는 것입니다. 아래 코드는 모두 정수 10에 해당하는 BigInteger 객체를 생성하는 코드입니다.   
```java
BigInteger ten1 = BigInteger.TEN;
BigInteger ten2 = new BigInteger("10");
BigInteger ten3 = new BigInteger("10");
BigInteger ten4 = BigInteger.valueOf(10);
BigInteger ten5 = BigInteger.valueOf(10);
```
참조변수 ten1은 미리 정의된 상수필드를 그대로 가져왔고, ten2와 ten3는 문자열을 인자로하는 생성자를, 그리고 ten4와 ten5는 valueOf() 팩토리 메서드로 각각 객체를 생성했습니다. 각 방법이 어떤 차이가 있을까요?   

ten1 ~ ten5 까지를 두 그룹으로 나눠보면 {ten1, ten4, ten5}와 {ten2, ten3}로 구분할 수 있습니다. 첫 번째 그룹의 특징은 모두 같은 객체를 가리킨다는 점이고, 두 번째 그룹은 같은 10을 표현하지만 서로 다른 객체를 가리킵니다. 즉, 첫 번째 그룹의 각 원소에 대한 동등비교 연산의 결과가 모두 "참"인 반면 두 번째 그룹은 "거짓"입니다.   

요약하면, valueOf() 메서드는 캐쉬된 객체를 공유하는 방식으로 객체를 생성(참조)하는 특징이 있습니다.   

#### 2. Immutable
BigInteger 객체는 모두 String 객체처럼 immutable 객체입니다. 따라서 한번 생성된 객체의 상태를 변경할 수 없습니다. 예를 들면, 다음 코드는n   
```java
public static void immutabilityTest() {
    BigInteger guess = new BigInteger("2");
    guess.add(new BigInteger("3"));
    System.out.println(guess);
}
```
guess 객체에 3을 더해 5가 출력될 것이라 예상하지만 결과는 2가 출력됩니다. 이것은 guess 객체의 상태를 2에서 5로 변경하는 것이 아니라 상태가 5인 새로운 BigInteger 객체를 생성한 결과입니다. 따라서 BigInteger 객체의 상태 갱신 코드는 다음과 같은 형태로 작성해야 합니다.   
```java
BigInteger result = BigInteger.valueOf(0);
for(int i=0; i<10; i++) {
    result = result.add(BigInteger.valueOf(i));
}
return result;
```
