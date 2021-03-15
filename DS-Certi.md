§ Day 01 (Bit operator & Linked List) 
==============

□ C++ Syntax
```c
// long long -> ll 로 대체 가능
typedef long long ll;	   

// LM = 1000000 
// e 뒤의 숫자만큼 10이 곱해지고 int 로 캐스팅 하기 ! 
// 2e3 = 2000
int LM = (int)1e6; 	   

// 삼항연산자  
// 조건 ? 참 : 거짓
int max = a > b ? a : b;   

// string 과 int 한 번에 받아 for 문 
char in[100];
int B;
scanf("%s%d", in, &B);

for (int i = 0; in[i]; i++) // while in[i] is True
```

□ Bit-wise Operator 
---------------
 - AND (&)
 - Left / Right shift #picture# (>> / <<) 
   + 
     . 

□ Base Conversion 
---------------
 - Horner's method 
   + #picture#
 
 
□ [A] 진법 변환 
---------------
 - A 진법 수 N 을 입력 받아 B 진법 수로 출력하는 프로그램 작성
   + N 에 사용되는 값은 0 ~ 9, A ~ Z 이다. 

 - **```오답노트```**
   + %s 로 입력받은 문자열에 대해 for 문을 사용할 때에는 조건을 in[i] 로만 주어도 된다. 
   + int 로만 받기에 너무 큰 숫자일 경우 오답이 발생할 수 있다 ! 따라서 long long 을 define 해서 사용하자.

```c
#include <stdio.h>

typedef long long LL;

int A, B;
char in[100], out[100];

// ASCII code : '0' (48) 'A' (65) 'a' (97)
int conv(char ch)
{
	return ch >= 'A' ? ch - 'A' + 10 : ch - '0';
}

char reconv(int in)
{
	return in >= 10 ? 'A' + in - 10 : in + '0';
}

LL base_conv_to_decimal(int A, char in[])
{
	LL ret = 0;

	for (int i = 0; in[i]; i++) // in[i] is True
		ret = (ret * A + conv(in[i]));

	return ret;
}

int base_conv_from_decimal(int B, LL in)
{
	if (in == 0) {
		out[0] = reconv(0);
		return 0;
	}

	int i;
	LL rest = in;

	for (i = 0; rest > 0; i++) {
		int temp = rest % B;
		rest /= B;
		out[i] = reconv(temp);
	}
	return i - 1;
}


int main()
{
	freopen("input.txt", "r", stdin);

	while (1) {

		scanf("%d", &A);
		if (A == 0) break;

		scanf("%s%d", in, &B);

		LL temp = base_conv_to_decimal(A, in);
		int len = base_conv_from_decimal(B, temp);

		for (int i = len; i >= 0; i--)
			printf("%c", out[i]);

		printf("\n");
	}

	return 0;
}
```

□ Two Pointers
---------------
 - 포인터가 같은 방향으로 진행하는 경우 
   + ex) 연속된 부분 수열합이 6이 되는 개수 (단, 수열 값이 0 이상인 경우) 

□ Sliding Window
---------------
 - two pointer 와 비슷하고 크기만 고정 
 - 매번 마지막 다음 위치를 포함하고 맨 처음 위치를 제거 

□ [B] 수열 
---------------
```c
#ifdef THIS_CODE_IS_RUNNING

#include <stdio.h>
#define MAX int(1e5 + 5)

int N, K, in;
int sum[MAX], max = -5555555;

void input_data()
{
	freopen("input.txt", "r", stdin);
	
	scanf("%d %d", &N, &K);
	
	int temp = 0;
	for (int n = 0; n < N; n++)
	{
		scanf("%d", &in);
		sum[n] = temp + in;
		temp += in;
	}
}

int main()
{
	input_data();

	for (int i = K - 1; i < N; i++)
	{
		int temp = sum[i] - sum[i - K];
		max = (max < temp) ? temp : max;
	}

	printf("%d\n", max);
	return 0;
}

#endif
```











