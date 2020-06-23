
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

 - super()는 일반적으로 __init__() 메소드에서 부모를 제대로 초기화 하기 위해 사용된다.

```python
 16 class A: 
 17     def __init__(self):
 18         print ('\nA.__init__() : ', end='')
 19         self.x = 0
 20          
 21 class B(A):
 22     def __init__(self):
 23         super().__init__()
 24         print ('\nB.__init__() : ', end='')
 25         self.y = 1     
 26          
 27 if __name__ == '__main__':
 28     b = B()
 29     print (b.x, b.y)
```

 - proxy 대리자 디자인 pattern ... 
   * python 의 특별 메소드를 오버라이드한 코드에서 super()를 사용하기도 한다. 
   * __getattr__(self, name): 자신에게 없는 속성을 접근 했을 때 호출됨. 그 때 그 속성 (변수) 이름이 name 으로 전달된다. 
   * 자신에게 있는 속성에 접근했을 때에는 __getattr__에는 접근하지 않음. 자기가 포함하고 있는 멤버인 _obj 에 접근할때에는 호출되지 않음. 
   * 아래 코드에서 p는 a와 똑같은 역할을 하고 있게 된다. 
   * get 으로 꺼내오는 건 Proxy 가 할 수 있는데 과연 set 도 가능할까 ? 

   * __setattr__(self, name, value): 자신에게 있거나 없는 경우 호출됨. 즉 무조건 호출됨 ! 
   * __setattr__() 구현에 이름 확인이 들어 있다. 만약 이름이 밑줄로 시작하면 super()를 사용해서 __setattr__() 의 원래 구현을 호출한다. 


```python
  1 class Proxy:
  2     def __init__(self, obj):
  3         self._obj = obj
  4      
  5     def __getattr__(self, name):
  6         print (f"Proxy.__getattr__(name = {name})")
  7         return getattr(self._obj, name)
  8      
  9     def __setattr__(self, name, value):
 10         print (f"Proxy.__setattr__(name = {name}, value = {value})")
 11         if name.startswith('_'):
 12             # 내 함수는 이미 오버라이딩 되었기 때문에 부모쪽에 있는 __setattr__ 을 사용해주면 된다. 
 13             super().__setattr__(name, value)
 14         else:
 15             setattr(self._obj, name, value)
 16      
 17 if __name__ == '__main__':
 18     class A:
 19         def __init__(self, x):
 20             self.x = x
 21         def spam(self):
 22             print ("A.spam")
 25     a = A(42)
 26     p = Proxy(a)
 27      
 28     print (p.x)
 29     print (p._obj)
 30     print (p.spam())
 31      
 32     p.x = 37
 33     print ('should be 37 : ', p.x)
 34     print ('should be 37 : ', a.x)          
```


```python
# output
''' 맨 처음에 __init__ 함수에서 _obj 를 set 할 때에도 __setattr__ 이 호출된다. 
Proxy.__setattr__(name = _obj, value = <__main__.A object at 0x7f863c9e4668>)
Proxy.__getattr__(name = x)
42
<__main__.A object at 0x7f863c9e4668>
Proxy.__getattr__(name = spam)
A.spam
None
Proxy.__setattr__(name = x, value = 37)
Proxy.__getattr__(name = x)
should be 37 :  37
should be 37 :  37
```

 - 다이아몬드 상속
   * 아래 코드처럼 C 에서 부모를 각각 호출하면 base 의 초기화가 2번 초기화 되어버린다. 

```python
  1 class Base:
  2     def __init__(self):
  3         print ('Base.__init__')
  4      
  5 class A(Base):
  6     def __init__(self):
  7         Base.__init__(self)
  8         print ('A.__init__')
 10 class B(Base):
 11     def __init__(self):
 12         Base.__init__(self)
 13         print ('B.__init__')
 14      
 15 class C(A,B):
 16     def __init__(self):
 17         A.__init__(self)
 18         B.__init__(self)
 19         print ('C.__init__')
 20      
 21 if __name__ == '__main__':
 22     c = C() 
```

 - C.__mro__ 라는 멤버가 있다. (method resolution order) 
   * super가 부모쪽을 호출을 할 때 어떤 경로로 호출할지에 대한 order 
   * python 에서는 base를 한번만 호출해주기 위한 방법이 필요한데, 바로 super()를 사용하면 된다. 

```python
  1 class Base:
  2     def __init__(self):
  3         print ('Base.__init__')
  4          
  5 class A(Base):
  6     def __init__(self):
  7         #Base.__init__(self)
  8         super().__init__()
  9         print ('A.__init__')
 10          
 11 class B(Base):
 12     def __init__(self):
 13         #Base.__init__(self)
 14         super().__init__()
 15         print ('B.__init__')
 16          
 17 class C(A,B):
 18     def __init__(self):
 19         #A.__init__(self)
 20         #B.__init__(self)
 21         super().__init__()                                                                                                                                                                                    
 22         print ('C.__init__')
 23    
 24          
 25 if __name__ == '__main__':
 26     c = C()
 27     print (C.__mro__)
``` 

   * C 위에 부모가 A 위에 부모가 B 위에 부모가 Base 인 것. 
   * 왜 A 위에 부모가 B 이지 ? 
   * C 가 상속된 순서대로 super 를 결정한다. (class C(A, B) :  라고 했기 때문에 C의 부모는 A, B) 

```python
# output
(<class '__main__.C'>, <class '__main__.A'>, <class '__main__.B'>, <class '__main__.Base'>, <class 'object'>)
```

(30:14)




































































