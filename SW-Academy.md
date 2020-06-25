§ Intro
========

 - main.cpp 와 user.cpp 로 구성
 - 강의 코딩 스타일 : IDE : VS2019 (보조 codeblocks(
 - #define LM 1000 보다는 const int LM = 1000
 - 식별자 : ClassName 은 대문자로 시작 


§ Divide and Conquer
====================

__Merge Sort__
---------------

 - O(N * log(N)) : 각 level 마다 N 번씩 연산이 이루어 지며 총 log(N) 만큼의 층으로 구성
 - 크기가 N인 배열을 절반씩 쪼개어 크기가 1이 되면 바로 전 배열의 원소간 비교를 수행하며 merge 

 - merge 과정
   + 앞쪽 절반과 뒤쪽 절반이 각각 정렬된 상태이다. 
   + 앞쪽 배열의 index i 와 뒤쪽 배열 index j 를 비교하여 작은 값을 새로운 배열에 대입한다. 
   + 한쪽 배열의 index가 범위를 초과하면, 새로운 배열의 나머지 부분은 다른 한쪽의 배열로 채운다. 
   + 이 때, 이 배열은 이미 정렬된 상태이므로 그대로 채워주면 된다. 

```c
/*
 :: Merge Sort ::
	divide → conquer → merge 
*/

#include <stdio.h>

const int SIZE = (1000 + 5);
int N, in[SIZE], trr[SIZE];

void inputData() 
{
	scanf("%d", &N);
	for (int i = 0; i < N; i++)
		scanf("%d", in + i);		// &in[i]
}

void printData(int *arr)
{
	for (int i = 0; i < N; i++)
		printf("%d ", arr[i]);
	puts("");						// printf("\n");
}

void mergeSort(int *arr, int s, int e)
{
	if (s >= e) return;				// 0. base condition

	int m = (s + e) / 2;			// 1. divide
	mergeSort(arr, s, m);			// 2. conquer
	mergeSort(arr, m + 1, e);

	int i = s, j = m + 1, k = s;	// 3. merge
	for (k = s; k <= e; k++)
	{
		if (j > e) trr[k] = arr[i++];
		else if (i > m) trr[k] = arr[j++];
		else if (arr[i] <= arr[j]) trr[k] = arr[i++];
		else trr[k] = arr[j++];
	}

	for (i = s; i <= e; i++)		// 4. copy
		arr[i] = trr[i];

	printData(arr);

}

int main()
{
	// freopen("input.txt", "r", stdin);
	inputData();
	mergeSort(in, 0, N - 1);
	return 0;
}
```

__수열 복원__
-------------

 - 문제 개요 
   * N 명의 학생들이 일렬로 늘어서 있으며 각 학생들은 1 ~ N 까지의 번호가 적인 카드를 한 장씩 들고 있다. 
   * 같은 번호가 적힌 카드는 없다. 
   * orderCheck(int left, int right) 함수는 left 번째 학생이 right 번째 학생보다 작다면 1, 아니면 0 을 반환한다. 
   * 최소의 질의 (함수 호출)로 학생들이 서 있는 순서대로 카드 번호를 알아내는 프로그램을 작성하시오. 

 - 해결 방안 1
   * 학생 번호를 배열의 인덱스로, 수를 배열의 값으로 생각할 수 있다. 
   * 배열에 담긴 수들은 1 ~ N 까지의 수로 이루어진 순열 중 하나. 
   * orderCheck(int left, int right) 함수 호출은 비교 횟수와 정비례 

 - 비교 횟수에 제한이 없다면 ?  
   * 모든 원소를 1이라고 가정하고 다른 모든 수와 비교하여 자신보다 작은 수가 나올 때마다 1씩 증가한다. 
   * O(N^2)

 - 해결 방안 2
   * 학생이 갖고 있는 수에 따라 index가 정렬되어 있다면 ? 
   * 학생 번호는 모르지만 첫 번째 학생은 1 을 N 번째 학생은 N 을 가지고 있을 것이다. 
   * 학생이 가지고 있는 수에 따라서 오름 차순 정렬할 수 있을까? 
   → **학생 번호는 배열의 index 다 ! **
   * 학생 번호를 차례로 담은 배열을 만들고, 학생 번호를 합병 정렬한다. 
   * N 번 순회하며 학생이 가진 번호를 기록한다. 
   * 예시 - 학생(카드) :  1(5) 2(3) 3(4) 4(2) 5(1) 
   * 학생의 index를 갖는 index[] 를 만든다. index(context) : 1(1) 2(2) 3(3) 4(4) 5(5) 
