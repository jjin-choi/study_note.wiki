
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

 - log level 에 따라서 모드에 따라 log를 남길 수 있도록 
   * @logged(logging.DEBUG) 의미는, add = logged(logging.DEBUG)(add) 와 동일하다 
   * log level, module name, 함수명 으로 남길 수 있는 코드 
   * 함수 별로 단계를 다르게 할 수 있음

```python
from functools import wraps
import logging

def logged(level, name=None, message=None):
    def decorate(func):
        logname = name if name else func.__module__
        log = logging.getLogger(logname)
        logmsg = message if message else func.__name__

        @wraps(func)
        def wrapper(*args, **kwargs):
            log.log(level, logmsg)
            return func(*args, **kwargs)
        return wrapper
    return decorate

@logged(logging.DEBUG)
def add(x, y):
    return x + y

@logged(logging.CRITICAL, 'example')
def spam():
    print('Spam!')

if __name__ == '__main__':
    import logging
    logging.basicConfig(level=logging.DEBUG)
    print(add(2,3))
    spam()
```

__3. 사용자가 조절 가능한 속성을 가진 데코레이터__

 - 함수를 감싸는 데코레이터 함수를 작성하는데, 사용자가 실행 시간에 동작성을 변경할 수 있도록 속성을 조절하고 싶은 경우 
   * 즉, log level 이 DEBUG level 로 정해진 것을 동적으로 바꿀 수 있는가. 
   * 함수 이름 이나 모듈 이름 등을 동적으로 바꾸기

 - nonlocal level 이라고 설정해주면 한번 지정된 level 을 변경 할 수 있음. 
   * @attach_wrapper 에서 set_level 을 wrapper 해주는데, set_level = attach_Wrapper(wrapper)(set_level)

 - partial ? 이 뭘까 
   * 함수 인자 중에 특정 하나를 어떤 값으로 고정하고 싶을때 사용한다. 
   * 인자가 여러개이여도 유저가 사용할 때에는 특정 인자만 사용할 수 있는 기능 
   * attach_wrapper 에서의 첫번째 인자는 wrapper 이라고 고정시킨 것. 

__5. 데코레이터를 사용해서 함수에서 타입 확인__
 
 - 함수의 매개변수 타입을 강제적으로 확인하는 기능
 - 모든 매개변수에 대해 타입을 명시하거나 혹은 부분만 지정할 수 있어 데코레이터가 어느 정도 유연함

 - signature : 함수에서 넘긴 실제 인자를 뽑아오는 것. 그 타입에 대해서는 뽑아오지 않음. 
   * sig = signature(func) 한 후 sig.bind_partial(...) 을 하게 되면 type과 value를 list로 서로 묶어준다.
   * closure 에 의해서 원래 넘어와야 할 type 이 저장되어 있으면 type 을 체크할 수 있음  

__6. 데코레이터를 클래스의 일부로 정의__

 - 클래스 내부 method는 2종류. 
   * instance method : 객체의 주소가 넘어감
   * class method : class method 라는 데코레이터
   * wraps (원본 함수의 데이터 저장을 위해서 가장 먼저 씌워준다.)