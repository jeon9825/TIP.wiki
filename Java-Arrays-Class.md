## 1. 가변 파라미터 메소드
### 1) 가변 파라미터 메소드란

## 2.

## 3. Arrays 클래스
### 1) Arrays 클래스
Arrays 클래스는 유틸러티 클래스이다.  
배열을 다룰 때 유용한 메소드들이 Arrays 클래스에 구현되어 있다.   
Arrays 클래스의 메소드는 대부분 static 메소드이다.   
Arrays 클래스의 메소드는 this 객체에 어떤 작업을 하는 메소드가 아니고,   
첫째 파라미터로 받은 배열에 대해서 어떤 작업을 하는 때문에 static 메소드이다.   

Java 언어의 배열은 어떤 클래스의 객체이고, 
그 클래스는 Object 클래스로부터 equals 메소드, hashCode 메소드, toString 메소드를 상속 받았기 때문에, 배열에 대해서 위 메소드들을 사용할 수 있다.

### 2) Arrays 클래스의 메소드
아래 내용에서는 T는 generic parameter 이다. 즉, T 위치에 어떤 타입이든 사용 가능하다.   
- static List<T> asList(T... a)    
   파라미터 값들로 List<T> 타입의 객체를 생성하여 리턴한다.
   asList 메소드의 파라미터는 가변 파라미터이다.
   예) List<String> stringList = Arrays.asList("one", "two", "three");

- static int binarySearch(T[] a, T key)    
   배열 a에서 key 값을 찾아서 index를 리턴한다.
   배열 a에서 key 값이 없는 경우에는 key 값을 끼워 넣을 위치를 (index * -1) -1 값으로 리턴한다.
**Arrays.sort()** 를 진행한 후 binarySearch()를 한다.

- static T[] copyOf(T[] a, int newLength)    
   newLength 길이의 배열을 생성하고, a 배열의 값들을 새 배열에 복사하고, 새 배열을 리턴한다.

- static T[] copyOfRange(T[] a, int from, int to)   
   배열 a에서 from index 위치에서 to index 위치까지의 값들로 구성된 새 배열을 생성하여 리턴한다.

- static boolean equals(T[] a1, T[] a2)   
   배열 a1의 원소에 대해서 equals 메소드를 호출하여 배열 a2에서 같은 위치(index)의 원소 equality를 비교한다.

- 
