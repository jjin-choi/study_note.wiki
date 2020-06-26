
§ Meta Programming
==================
https://github.com/imguru-mooc/python_intermediate/tree/master/3.%EB%A9%94%ED%83%80%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D


__1. 함수 감싸기 (데코레이터)__

 - 함수에 추가적인 처리 (로깅, 타이밍 등)을 하는 레퍼 레이어를 넣고 싶은 경우
 - meta data : 함수의 부가적인 정보들
   * 함수의 이름, argument, doc 문자열, annotation (인자의 주석) 등
   * 여러 줄 주석 처리는 ''' ''' 을 이용하면 되고 이를 doc 문자열 이라고 한다. 
   
 - 단순히 함수에 decorator 를 씌우면 함수의 meta 정보가 사라지게 된다. 
   * 이를 막기 위해 @wraps(func) 을 추가해주었다. 

```python
# ------------- # 
#   version 1   #
# ------------- #

import time
from functools import wraps

def timethis(func):
    # wrapper = wraps(func, wrapper) 로 넘어간 것과 같다
    # 이 코드에서는 wraps(countdown)(wrapper) 를 넘겨주는 것과 같다. 
    # wraps(countdown) 에서 meta data 를 뽑아서 다시한번 데코레이터를 씌우는 것

    @wraps(func)     # 새로 추가된 부분 (함수형 데코레이터) 

    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(func.__name__, end-start)
        return result
    return wrapper

if __name__ == '__main__':
    # 아래 코드는 사실 이런 의미가 된다. 
    # countdown = timethis(countdown)
    # 따라서 함수에 인자로 들어간 countdown 과 함수 return 으로 값을 갖게 된 countdown 은 전혀 다른 존재

    @timethis               
    def countdown(n:int):
        while n > 0:
            n -= 1

    countdown(100000)
    countdown(10000000)
```

```python
# ------------- # 
#   version 2   #
# ------------- #

import time
from functools import wraps

def timethis(func):
    '''
    Decorator that reports the execution time.
    '''
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(func.__name__, end-start)
        return result
    return wrapper

if __name__ == '__main__':
    @timethis
    def countdown(n:int):
        '''
        Counts down
        '''
        while n > 0:
            n -= 1

    countdown(100000)
    print('Name:', countdown.__name__)
    print('Docstring:', repr(countdown.__doc__))
    print('Annotations:', countdown.__annotations__)
```

__2. 데코레이터 풀기__

 - 함수에 데코레이터를 적용했는데, 이를 취소하고 원본 함수에 접근하고 싶다. 
   * @wraps 를 사용해서 데코레이터를 올바르게 구현했다고 가정하면, 원본함수에는 __wrapped__ 속성으로 접근할 수 있다. 


```python
from functools import wraps

def decorator1(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print('Decorator 1')
        return func(*args, **kwargs)
    return wrapper

def decorator2(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print('Decorator 2')
        return func(*args, **kwargs)
    return wrapper

@decorator1
@decorator2
def add(x, y):
    return x + y

# add = decorator2(add)
# add = decorator1(add)
# 하지만 decorator1 부터 호출됨 

print(add(2,3))

print(add.__wrapped__(2,3))

# print(add.__wrapped__.__wrapped__(2,3))
# 두 번 decorator 를 벗겨내서 원본 함수를 접근할 수 있을까? YES ! 
```

 - __wrapped__ 는 decorator 를 씌우면 생기며 한번 푸는 것과 같다. 
   * 따라서 decorator1 이 풀려서 그 안에 decorator2 부터 수행되게 된다. 
   * 단 __wrapped__ 도 원본 함수의 함수 객체를 저장하기 위해서 wraps(func) 이 필요하다. 

(2. 메타데이터 08:04) 

