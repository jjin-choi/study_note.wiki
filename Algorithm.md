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


§ Generic sort
==============

__1. generic swap__  
 - swap 함수는 call by address로 구현하여 실제 값이 swap 될 수 있도록 한다. 
 - 인자로 받아오는 type을 모두 지원해줘야 하는데, c에서는 함수 오버로딩을 지원하지 않으므로 
 - 이때 쓸수 있는 technique 이 void pointer
 - integer 4 byte / double 8 byte / char 4 byte 이기 때문에 int size 인자를 추가한다.

```c
void swap (char *a, char *b, int size) 
{
   int i;
   char t;
   for (i=0; i<size; i++) {
      t = *a[i];
      *a[i] = *b[i];
      *b[i] = t;
   }
}

// main
int a, b;
int ad, bd;

swap (&a, &b, sizeof(a));
swap(&ad, &bd, sizeof(ad);
```

 - caller 에서 warning이 많이 발생하기 때문에 이를 막기 위해서 명시적 casting을 해준다. 
 - 즉 &a, &b 로 넘겨주는게 아니라, 함수의 인자 type에 맞게 casting 하여 넘겨준다. 

```c
swap( (char*)&a, (char*)&b, sizeof(a) )
```

 - 하지만 이렇게 되면 사용할때마다 캐스팅을 해주느라 쓰기 불편해진다. 
 - 이를 해결하기 위해 void pointer을 사용하자 ! 
 - 하지만 void pointer을 쓸때는 첨자를 사용할 수 없다. (ex. *a[i])
 - 따라서 실제로 주소에 접근할 때 casting을 하여 컴파일러에게 얼마만큼 움직이면 될지를 알려주어야 한다. 

```c
void swap (void *a, void *b, int size) 
{
   int i;
   char t;
   char *aa = (char*)a;
   char *bb = (char*)b;

   for (i=0; i<size; i++) {
      t = *aa[i];
      *aa[i] = *bb[i];
      *bb[i] = t;
   }
}
```

```c
void generic_swap(void *a, void *b, int size)
{
   char t;
   do {
      t = *(char *)a;
      *(char *)a++ = *(char *)b;
      *(char *)b++ = t;
   } while (--size >0);
// 실제 generic swap 함수
// size를 0과 비교하기 때문에 (우리가 짠 코드는 i과 size 비교) 좀더 유리하다
```



}
```

__1. generic sort__  
 -  
 - 


```c
void bubble(int *a, int n)
{

int i, j;
for (i=0; i<n-1; i++)
for (j=0;j<n-1-i; j++)
if (a[j] > a[j+1])
generic_swap(a+j, a=j+1, sizeof(a[0]));

}



int main()
{
int a[] = {4, 3, 5, 2, 7, 1, 6};
int i;

bubble(a, 7);
for (i=0; i<7;t++)
printf("%4d", a[i]);
printf("\n");
return 0;
}

```

 - 값이 필요한 알고리즘은 일반화 할 수 없다. 
 - 즉, sort에서는 값을 비교하기 위해 값이 필요하므로 sorting, 검색 등은 일반화 할 수 없다. 
 - void 포인터만으로는 짤 수 없다. → 일반화를 위한 ! "비교"를 유저에게 위임하자. 
 - 함수 포인터를 사용



ref ) https://github.com/imguru-mooc/opensource-datastructure-algorithm