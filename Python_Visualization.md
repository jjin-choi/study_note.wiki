## matplotlib
 - pyplot 객체를 사용하여 데이터 표시 
 - 그래프는 figure (도화지) 객체에 생성된다. 
 - plt.plot() 을 할때마다 적층되는 구조

```python
import matplotlib.pyplot as plt
```

 - figure 큰 그림판 안에 axes 로 구성 (따로 정의를 안해주면 그냥 default 에 그려주는 것) 

```python
fig = plt.figure()
fig.set_size_inches(10,5)
ax1 = fig.add_subplot(1,2,1) # 1번째 줄에 2개 중 1 번 째 

plt.legend(...)
plt.xlabel('')
plt.ylabel('')
plt.xticks('') # X 의 눈금 
plt.text() 
plt.annotate('line2', ...)

plt.xlim () # limitation
```

 - bar chart 에서는 잘 안쓰지만 세로로 쌓아 올릴 때에는 bottom 이라는 걸 지정해주면 됨

```python
bottom = np.sum(data[:i], axis=0)
```
