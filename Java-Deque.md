
## Method
### 추가하기
#### add
1. add(E e) : Deque의 마지막 Element를 삽입, rear에 데이터 삽입
2. addFirst(E e) : Deque의 front에 요소 삽입, front에 데이터 삽입
3. addLast(E e) : Deque의 rear에 요소 삽입, rear에 데이터 삽입

#### put
add와 동일하게 적용
1. put(E e) : Deque의 마지막에 Element를 삽입, rear에 데이터 삽입
2. putFirst(E e) : Deque의 front에 요소 삽입, front에 데이터 삽입
3. putLast(E e) : Deque의 rear에 요소 삽입, rear에 데이터 삽입

#### offer
add와 동일하게 작용
1. offer(E e) : Deque의 마지막에 Element를 삽입, rear에 데이터 삽입
2. offerFirst(E e) : Deque의 front에 요소 삽입, front에 데이터 삽입
3. offerLast(E e) : Deque의 rear에 요소 삽입, rear에 데이터 삽입

#### push
1. push(E e) : Deque의 앞 부분에 Elment 삽입, front에 데이터 삽입

### 삭제하기
#### poll
1. poll() : Deque의 제일 앞 Element를 제거한다. Queue에서 Element를 제거하는 것이라고 생각하면 된다. front 데이터 삭제
2. pollFirst() : Deque의 제일 앞 Element를 제거한다. front 데이터 삭제
3. pollLast() : Deque의 제일 뒤 Element를 제거한다. rear 데이터 삭제

#### pop
1. pop() : Deque의 제일 앞 Element를 제거한다. Stack에서 Element를 제거하는 것이라고 생각하면 된다, front 데이터 삭제

#### 참고
- Queue의 경우에는 FIFO:선입선출이기 때문에 제거해야 할 Element가 제일 front에 들어온 것이다. [add로 맨 처음에 들어온 것], 즉, 제일 앞에있는 Element
- Stack의 경우에는 LIFO:후입선출이기 때문에 제거해야 할 Element가 제일 rear에 들어온 것이다. [push로 맨 나중에 들어온 것], 즉, 제일 앞에 있는 Element


### 값을 제거하지 않고 확인만 하기
#### peek
1. peek() : Deque의 제일 앞 Element를 return 받는다. Element를 제거하지 않는다.
front 데이터 출력
2. peekFirst() : Deque의 제일 앞 Element를 return 받는다. front 데이터 출력
3. peekLast() : Deque의 제일 마지막 Element를 return 받는다. rear 데이터 출력

#### get
1. getFirst() : First에 있는 Element를 return 받는다. front 데이터 출력
2. getLast() : Last에 있는 Element를 return 받는다. rear 데이터 출력