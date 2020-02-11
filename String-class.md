### 문제
[1436 문제](https://www.acmicpc.net/problem/1436)   
[1436 코드]()   
```java
public static boolean con(int sum) {
		`String s = String.valueOf(sum);
		`return s.indexOf("666") >= 0;
}
```

### String 클래스
대표적인 Java 문자열은 String 클래스이다.   
String 객체는 생성된 뒤 문자열 값이 수정될 수 없다.   
String 클래스의 문자열 수정 메소드는 this의 문자열을 수정하는 것이 아니고, 수정된 새 문자열 객체를 리턴한다. this의 문자열은 수정되지 않는다.   

- char charAt(int index)   
   this 문자열에서 index 위치의 문자(char)를 리턴한다.   

- int compareTo(String s)   
   문자열을 **알파벳 순서로 비교** 한다.   
   this 문자열의 순서가 빠르면 음수를, s 문자열의 순서가 빠르면 양수를, 두 문자열이 같으면 0을 리턴한다.

- int compareToIgnoreCase(String s)   
   대소문자를 구별하지 않고 문자열을 비교한다.
   리턴값은 compareRo 메소드와 같다.

- boolean contains(CharSequence s)   
   파라미터 문자열 s가 this 문자열의 일부와 일치하면 true를 리턴한다.   
   즉, 문자열 s가 this 문자열에 들어있으면 true를 리턴한다.    

- boolean startsWith(String s)   
   this 문자열의 시작 부분이 문자열 s와 일치하면 true를 리턴한다.   

- boolean endWith(String s)    
   this 문자열의 끝이 문자열 s와 일치하면 true를 리턴한다.

- boolean equals(Object s)   
   this 문자열의 끝이 문자열 s와 일치하면 true를 리턴한다.

- boolean equalsIgnoreCase(Object s)   
   this 문자열이 문자열 s와 일치하면 true를 리턴한다. 대소문자 구별하지 않고 비교한디.   

- static String format(String format, Object... args)   
   C언어의 printf 함수와 유사하다.   
   첫번째 파라미터는 format string 이다. 이 format string과 그 뒤의 파라미터 값으로 문자열을 생성하여 리턴한다.

- int indexOf(Stirng s)   
   this 문자열에서 문자열 s를 찾아서 그 위치(index)를 리턴한다.   
   this 문자열에서 문자열 s가 들어있지 않다면 -1을 리턴한다.   

- boolean isEmpty()   
   this문자열의 길이가 0이면 true를 리턴한다.   

- int lastIndexOf(String s)   
   this 문자열에서 문자열 s를 찾아서 그 위치(index)를 리턴한다.   
   문자열 s가 여러번 들어있다면 마지막 위치를 리턴한다.   
   this 문자열에 문자열 s가 들어있지 않다면 -1을 리턴한다.   

- int length()   
   문자열의 길이를 리턴한다.   

- boolean matches(String regex)   
   파라미터로 주어진 regex 정규식(regular express)과 this 문자열이 일치하면 true를 리턴한다.   

- String replace(CharSequence s1, CharSequence s2)   
   this 문자열에서 문자열 s1을 전부 찾아서 s2로 치환한다.(find & replace)   
   그렇게 치환된 새 문자열을 리턴한다. this 문자열은 수정되지 않는다.   

- String replaceAll(String regex, String s2)   
   this 문자열에서 regex 정규식과 일치하는 부분을 전부 찾아서 s2로 치환한다.   
   그렇게 치환된 새 문자열을 리턴한다. this 문자열은 수정되지 않는다.   

- String[] split(String regex)   
   regex 정규식과 일치하는 부분을 기준으로 this 문자열을 쪼갠다.   
   그렇게 쪼개진 문자열 배열을 리턴한다.   

- String substring(int beginIndex)   
   this 문자열에서 beginIndex 위치에서 끝까지의 문자열을 리턴한다.   
   this 문자열은 수정되지 않는다.   

- String substring(int beginIndex, int endIndex)    
   this 문자열에서 beginIndex 위치에서 endIndex 직전까지의 문자열을 리턴한다. (endIndex 포함 X)    
   this 문자열은 수정되지 않는다.   

- String toLowerCase()   
   this 문자열에서 모든 대문자를 소문자로 변경한 새 문자열을 리턴한다.   
   this 문자열은 수정되지 않는다.   

- String toUpperCase()   
   this 문자열에서 모든 소문자를 대문자로 변경한 새 문자열을 리턴한다.   
   this 문자열은 수정되지 않는다.   

- String trim()  
   this 문자열의 시작 부분과 끝 부분의 공백을 제거한 새 문자열을 리턴한다.   
   this 문자열은 수정되지 않는다.  

- static String valueOf(int i) //또는 double d 등등    
   i값을 문자열로 변환하여 리턴한다.   


