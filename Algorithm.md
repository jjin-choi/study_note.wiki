§ Pattern Matching
==================
ref : http://www-igm.univ-mlv.fr/~lecroq/string/

__1. Bruth Force__  
 - x : pattern 
 - y : input
 - m : size of pattern
 - n : size of input
 - O( nm )

__2. Karp-Rabin__
 - data structure : hash 
 - hash를 이용하면서도 rehash macro를 구현하여 for loop 를 사용하지 않도록 한다. 

__3. Shift or__
 - bit mask / bit shift 사용
 - ASZIE : 256
 - O(nm) → O(n+m) 
 - S[ASIZE][pattern size] : 초기화 (1111 1111) 후 각 ASCII 값에 pattern 에 존재하는 위치 저장    
   * pattern: hello
   * S['h'] = 1111 1110
   * S['e'] = 1111 1101
   * S['l'] = 1111 0011
   * S['o'] = 1110 1111
   * lim = 0001 1111 에서 right shift 한번 후 ~() 을 붙인다.  (lim = ~(lim >>1))
   * j는 1부터 j<<=1 하여 m번 반복 

 - searching 용 bit : state
   * state는 lim 과 비교하고 state<<1은 S[y[i]] 와 비교한다. 
   * state<<1과 S[y[i]]를 OR 연산을 하여 그 결과를 state에 저장한다. 
   * 이 때, 둘다 0인 부분만 (즉 일치하는 부분) 만 0이 된다. 
   * pattern에 없는 글자는 S[' '] 에서 모두 1로 초기화 되어있기 때문에
   * pattern에 없는 글자를 만나면 state는 도로아미타불이 되어 1111 1111 (~0) 이 된다. 
   * pattern이 모두 일치하는 경우에만 lim > state가 된다. 
 - look-up table 을 만들어서 memory를 더 쓰기는 했지만, momory를 아끼기 위해 bit 사용 
 - 최대 한계 : m이 WORD (32 bits)보다 큰 경우 pattern을 저장할 수 없음
   * 확장 bit map을 만들면 되긴 하다. 
 - 하지만 아직도 n 회전을 한다. 적어도 n-m+1 만큼 for loop 한다. 

__4. Morris-Pratt__
 - example 
   * pattern :  g a g g g a g g
   * mpNext  : -1 0 0 1 1 1 2 3 4 
   * mpNext의 처음은 -1 default
   * mpNext 의 의미는, 틀린 문자열이 발견된 위치의 앞서 일치된 문자열속의 접두사와 접미사의 일치수. 즉, shift = i = mpNext[i] 값이 되어 shift 만큼만 밀어주면 된다. 
 - 밖의 for loop를 줄일 수 있다. 
 - 즉 접두사 접미사가 일치한 것에 대해서 또 비교를 하지 않아도 된다. 

__5. Knuth-Morris-Pratt__
 - example
   * pattern :  g a g g g a g g
   * kmpNext : -1 0 -1 1 1 0 -1 1 4
   * 이 예시에서는 mpNext 에 비해서 7 회전이 줄어들게 된다. (2배 이상 빠르다!) 
 - 미리비교를 수행하여 x[i] 와 x[j]를 먼저 비교한다. 
 
__6. Boyer-Moore__
 - 비교를 pattern의 뒤에서부터 한다. 
 - bad character : bad character 가 다시 만날때까지의 최소 길이 
    * 맨 뒷칸을 기준으로 몇칸 떨어져 있는지 기록한 table이 bmBc[] 이다. 만약 pattern에 값이 없으면 

ref ) https://github.com/imguru-mooc/opensource-datastructure-algorithm