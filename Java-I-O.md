`
BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));`

1. System.in   
키보드와 같은 사용자로부터 입력을 받는 표준 입력 스트림 객체를 나타낸다. 그래서, System.in의 리턴값은 InputStream이다.   
※ InputStream : 입력스트림으로부터 데이터를 byte 단위로 읽어오는 byte stream 이다.   

2. InputStreamReader   
InputStreamReader는 인자로, InputStream을 취해서 Reader 스트림형태로 변환한다. 변환시, 문자열 인코딩을 줄 수 도 있다.  
Reader스트림이란, InputStream과는 달리, 입력스트림에서 데이터를 character 단위로 처리한다.   

3. BufferedReader   
BufferedReader는 인자로 취한 Reader 스트림에 버퍼링 기능을 추가한 입력 스트림 클래스이다.   
버퍼를 둠으로써 파일, 네트워크와 같은 물리적 장치에서 데이터를 사용자가 요청할 때마다 매번 읽어오는 것보단, 일정량 사이즈로 한 번에 읽어온 후 버퍼에 보관한다.   
사용자가 요구 시, 버퍼에서 읽어온다. 결국 **속도를 향상**시키고, 시간의 부하를 줄일 수 있게 된다.   
그리고, 사용자가 사용하기 편리한 **readLine()** 과 같이 한 줄씩 읽어오는 메소드를 제공한다.
