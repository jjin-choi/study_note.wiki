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