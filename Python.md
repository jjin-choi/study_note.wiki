§ Intro
=======

- 강사명 : 김정인
- email  : jikim@imguru.co.kr
- github : https://github.com/imguru-mooc/python_intermediate
- Ref    : 파이썬 완벽 가이드 / Python Cookbook (데이비드 M. 비즐리) 

§ 
==

__1. 파이썬 함수의 특징__

```python
  3 def add(x, y):
  4     return x+y
  5  
  6 a= add(3, 4)
  7 print (a)
  8 print (type(add))
  9 print (add)
```

 - output
   + line 7 ) 7
   + line 8 ) <class 'function'>
   + line 9 ) <function add at 0x7f682f067e18>

```python
 11 import sys         
 12 sys.getrefcount(add) 
 13     
 14 add1 = add         
 15 a = add1(3, 4)     
 16     
 17 print(type(add1))  
 18 print (add1)       
 19 sys.getrefcount(add)  
````
 - add1 과 add 의 주소값이 같다 ↔ 같은 객체를 가리키고 있음
 - sys.getrefcount 는 뭘까?
 - 파이썬에서는 함수가 객체이다. (symbol로 가리킬 수 있는 모든 type이 모두 객체이다.)
 - 함수는 refcount = 0 일때 완전히 제거된다. 

__2. default parameter__

 - 인자는 함수를 호출했을 때 정해지지만, default parameter는 함수 정의 시에 정해진다. 
 
```python
  1 a = 10
  2  
  3 def foo(x=a):
  4     return x
  5  
  6 a = 5
  7 print (foo())  
```
 - default parameter는 정의 시 정해지며, runtime 상에서는 사라지지 않는다.

```python
 10 def foo(x, items=[]):
 11     items.append(x)
 12     return items
 13  
 14 print(foo(1))
 15 print(foo(2))
 16 print(foo(3))
```
 - 따라서 처음 정의시에는 None 이라고 넣고, None 일 때 생성하도록 수정

```python
 18 def foo(x, items=None):
 19     if items is None:
 20         items = []
 21     items.append(x)
 22     return items
 23  
 24 print(foo(1))                                                                                                                                                                                                 
 25 print(foo(2))
 26 print(foo(3))
```

__3. 가변 인자__

 - *가 붙은건, python 형태의 가변인자 (pointer가 아님)
 - 인자에 *을 사용하면 남아 있는 모든 인수가 튜플로서 packing되어 args 변수에 저장된다. 
 - 튜플은 값을 바꿀 수 없음
 - 키워드 인자 : foo(x=3, y=22, w='hello', z=[1,2]) 라고 넣어도 x, y, w, z 가 key 역할을 하여 실제 function foo 에서의 key 값을 찾아 값을 대입한다. 
   + 기본 인자랑 키워드 인자를 섞어서 넣을 수 있음 
   + 하지만 기본 인자는 순서대로 들어가기 때문에 뒤에 남은 키워드 인자는 앞에서의 기본 인자를 다시 설정해줄 수 없다. 

 - **가 붙으면, 가변 키워드 인수라고 한다. 
(10:36)



