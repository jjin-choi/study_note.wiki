§ Linked List
=============

1. Intro  
```python
# Linked List node
typedef struct _node
{
    int data;
    struct _node *next;
} NODE;

# global variable. 전체 Linked List의 head 
NODE *head; # node pointer
```

```python
# insert front function
void insert_data(int data)
{
    NODE *temp;
    temp = (NODE*)malloc(sizeof(NODE));
    temp->data = data;
    temp->next = head;
    head = temp;
}
```

2. display function
```python
void display(void)
{
    NODE *temp;
    system("clear");
    printf("head");
    # until temp is NULL
    for (temp=head;temp;temp=temp->next)
        printf("->[%d]", temp->data);
    printf("\n");
    getchar();
}
```

3. Generalized insert function
```
   1) front insert 만 가능
      - NODE *head 를 NODE head 로 변경하기
      - NODE pointer 에서 NODE 로 변경하여 중간에 node를 삽입할 경우를 대비하여 code 일반화
   2) process 에 1개만 존재할 수 있음
      - insert function 에서 head가 hard coding 되어있음. 
      - insert function 인자에 NODE pointer 추가 
      - 여러 head가 존재할 수 있도록 지역 변수로 설정할 때에는 _**반드시**_ 해주어야 함
        ex) NODE head = {0, };
```


4. memory 의존성 제거
