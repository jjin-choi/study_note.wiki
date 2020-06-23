
§ 클래스와 객체
===============

__1. 인스턴스의 문자열 표현식__
 
 - 인스턴스의 문자열 표현식을 바꾸려면 __str__() 와 __repr__() 메소드를 정의한다. 
   * 객체를 출력할 경우 기본적으로는 __st__() 함수가 호출된다. 
   * !r 은 기본값으로 __repr__() 함수가 호출된다.
   * { } 기본값으로 __str__() 함수가 호출된다. 
   * __repr__() 함수는 객체를 선언했을 때 형태 그대로를 만들어야 함.
   * 나중에 eval(repr(x)) == x 와 같은 text를 만드는 것이 표준이다. 

```python
  1 class Pair:
  2     def __init__(self, x, y):
  3         self.x = x
  4         self.y = y
  5  
  6     def __repr__(self):
  7         return f'Pair ({self.x!r}, {self.y!r})'
  8  
  9     def __str__(self):
 10         return f'({self.x}, {self.y})'
 11  
 12 p = Pair(3, 4)
 13 print (p)  
```

__2. 객체의 콘텍스트 관리 프로토콜 (with) 지원__

 - 객체가 context management protocal (with) 을 지원하게 구현
   * with 문 만나면 __enter__() 메소드가 호출
   * with 문 빠져 나갈때는 __exit__() 메소드가 호출

 - user 가 필요할 때만 socket을 만들기 위해 LazyConnection class를 만들어보자. 
   * with c as s : 를 하면 __enter__() 의 return 값이 as s 로 return 된다. 
   * with 내부의 코드 (context) 가 정상 종료 되었거나 비정상 종료 되었더라도 반드시 실행되어야 하는 경우에는 with 로 하면 된다. 

   
__3. 인스턴스를 많이 생성할 때 메모리 절약__

 - 객체 인스턴스마다 내부에 멤버를 저장할 목적으로 딕셔너리 (알파벳 순으로 구성) 를 구성한다. 이는 메모리 낭비의 원인이 된다. 
   * 동적으로 생성 / 제거가 가능하다. 
   * 내부 구조는 실시간 정렬 및 빠른 검색을 위한 RB tree로 되어있다. 메모리 낭비가 심하다.  
   * 하지만 모든 객체에서 이런 기능을 꼭 필요로 하지 않는다.. 
   * 이런 경우에는 RB tree 기능을 없애고 compact 한 배열로 관리하는 방법이 있는데, 바로 __slots__ 을 쓰면 된다. 

 - __slots__을 정의하면 파이썬은 인스턴스에 훨씬 더 압축된 내부 표현식을 사용한다. 
   * 인스턴스 마다 딕셔너리를 구성하지 않고 튜플이나 리스트 값은 부피가 작은 고정 배열로 인스턴스가 만들어진다. 
   * 이렇게 하면 __dict__ 이 사라지게 된다. 
   * 또한, 멤버 생성 / 제거가 불가능하다. 

```python
  1 class Date:
  2     __slots__ = ['year', 'month', 'day']
  3
 10 print (dir(d1)) 
```

__4. 관리 속성 만들기__

 - 인스턴스 속성을 얻거나 설정할 때 추가적인 처리 (type check, 검증 등)을 하고 싶을때 @property 이용한다. 
   * 함수 내부에서 사용되는 변수에는 _를 붙여서 사용한다. 
   * python 에서는 접근 지정자 (private, public) 이 없기 때문에 getter setter 을 사용할 필요가 없음. 
   * @는 decorator 이고 property 함수에 getter, setter를 넘겨주면 된다. 
   * property 라는 객체가 존재하고, 여기에 first_name 을 넣어서 다시 first_name 으로 받아온 것을 first_name.setter에 집어넣은 걸 다시 first_name 으로 넣어줌 

 - property 객체 이름에다가 setter를 집어 넣어주면 된다. 
   * @first_name.setter 로 데코레이터를 지정하면 해당 속성을 변경하려 할 때 자동으로 호출된다. 
   * 이 때 타입을 검사할 수 있고 문자열이 아닌 경우 예외를 던진다.

```python
  1 class Person:
  2     def __init__(self, first_name):
  3         self.first_name = first_name
  4      
  5     @property
  6     def first_name(self):
  7         return self._first_name
  8      
  9     '''
 10     def first_name(self):
 11         return self._first_name
 12      
 13     first_name = property(get_first_name)
 14     '''
 15      
 16     @first_name.setter
 17     def first_name(self, value):
 18         if not isinstance(value, str):
 19             raise TypeError('Expected a string')
 20         self._first_name = value
 21      
 22     '''
 23     first_name = first_name.setter(set_first_name)
 24     '''  
 25      
 27 if __name__ == '__main__':
 28     a = Person('Guido')
 29     print(a.first_name)
 30      
 31     a.first_name = 'Dave'
 32     print(a.first_name)
 33      
 34     try:
 35         a.first_name = 42
 36     except TypeError as e:
 37         print (e)                                             
```

__5. 부모 클래스의 메소드 호출__

 - 부모의 메소드를 호출하려면 super() 함수를 사용한다. 

```python
  1 class A:
  2     def spam(self):
  3         print ('A.spam')
  4         
  5 class B(A):
  6     def spam(self):
  7         print ('B.spam')
  8         super().spam()                                                                                                                                                                                        
  9         
 10         
 11 if __name__ == '__main__':
 12     b = B()
 13     b.spam()
```




































