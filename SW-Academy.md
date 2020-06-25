§ Intro
========

 - main.cpp 와 user.cpp 로 구성
 - 강의 코딩 스타일 : IDE : VS2019 (보조 codeblocks(
 - #define LM 1000 보다는 const int LM = 1000
 - 식별자 : ClassName 은 대문자로 시작 


§ Divide and Conquer
====================

□ Merge Sort
-------------
 - O(N * log(N)) : 각 level 마다 N 번씩 연산이 이루어 지며 총 log(N) 만큼의 층으로 구성
 - 크기가 N인 배열을 절반씩 쪼개어 크기가 1이 되면 바로 전 배열의 원소간 비교를 수행하며 merge 

 - merge 과정
   + 앞쪽 절반과 뒤쪽 절반이 각각 정렬된 상태이다. 
   + 앞쪽 배열의 index i 와 뒤쪽 배열 index j 를 비교하여 작은 값을 새로운 배열에 대입한다. 
   + 한쪽 배열의 index가 범위를 초과하면, 새로운 배열의 나머지 부분은 다른 한쪽의 배열로 채운다. 
   + 이 때, 이 배열은 이미 정렬된 상태이므로 그대로 채워주면 된다. 

```c
const int SIZE = (100 + 5);
int trr[SIZE];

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

}
```



□ 이진 탐색
-----------