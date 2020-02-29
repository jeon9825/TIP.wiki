# ArrayList 클래스
## 1. ArrayList 클래스 특징
### 1) ArrayList 클래스 특징
배열처럼 사용할 수 있다. 즉, index를 이용하여 값을 저장하고 꺼낸다. (List 인터페이스에 선언된 메소드들의 사용법)   

동적으로 크기가 변한다.   
값이 삽입될 때, 공간이 부족하면, 자동으로 크기가 커지고,   
값이 삭제될 때, 빈 공간이 너무 많다면, 자동으로 크기가 줄어든다.   

thread-safe 하지 않다.   

**LinkedList 클래스와 ArrayList 클래스 비교**   
둘다 List 인터페이스를 implements 했다.    
그래서 사용방법이 같지만, 내부 구현이 다르다.   

### 2) ArrayList 객체 생성
**ArrayList 클래스 생성자**
- ArrayList()
   Constructs an empty list with an initial capacity of ten.

-  ArrayList(int initialCapacity)   
   Constructs an empty list with the specified initial capacity.   

**add 메소드**
- boolean add(E e)
Appends the specified element to the end of this list.

- void add(int index, E element)   
Inserts the specified element at the specified position in this list.   

### 3) 다른 Collection 객체로부터 ArrayList 객체 생성   
**ArrayList 클래스 생성자**
- ArrayList(Collection<? extends E> c)
   Constructs a list containing the elements of the specified collection,   
   in the order they are returned by the collection's iterator.   

**add 메소드**
- boolean addAll(Collection<? extends E> c)   
   Appends all of the elements in the specified collection to the end of this list,
   in the order that they are returned by the specified collection's iterator.   

### 4) accessing elements
- boolean isEmpty()
   Returns true if this list contains no elements.

- E get(int index)   
   Returns the element at the specified position in this list.

- E set(int index, E element)   
   Replaces the element at the specified position in this list with the specified element.   
   Returns the element previously at the specified position.   

- int size()
   Return the number of elements in this list.   

### 5) removing elements
- void clear()   
   Remove all of the elements from this list.   

- E remove(int index)   
   Removes the element at the specified position in this list.   
   Returns the element that was removed from the list.   

- boolean remove(Object o)   
   Removes the first occurence of the specified element from the list, if it is present.   

- boolean removeAll(Collection<?> c)   
   Removes from this list all of its elements that are contained in the specified collection.   

- boolean removeIf(Predicate<? super E> filter)   
   Removes all of the elements of this collection thar satisfy the given predicate.   

- boolean void removeRange(int fromIndex, int toIndex)   
   Removes from this list all of the elements whose index is between fromIndex, inclusive ,and toIndex, exclusive.   

- boolean retainAll(Collection<?> c)   
    Retains only the elements in this lsit that are contained in the specified collection.   
