§ Linked List
=============

__1. Intro__  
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

__2. Display function__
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

__3. Generalized insert function__<br/>
    - Drawback<br/>
        1) front insert 만 가능 혹은 맨 앞 삽입과 그렇지 않을 때 코드가 달라짐 <br/>
        2) process 에 1개만 존재할 수 있음<br/>
           insert function 에서 head가 hard coding 되어있음. <br/>

    - Solution<br/>
        1) NODE *head 를 NODE head 로 변경하기<br/>
           NODE pointer 에서 NODE 로 변경하여 중간에 node를 삽입할 경우를 대비하여 code 일반화<br/><br/>
        2) insert function 인자에 NODE pointer 추가 <br/>
           여러 head가 존재할 수 있도록 지역 변수로 설정할 때에는 반드시 **`초기화`** 해주어야 함<br/>
           ex) NODE head = {0, };<br/>

__4. Memory dependency__<br/>
    - Drawback<br/>
        1) insert_data 에서 malloc을 사용하면 heap 에 잡으라고 강요하는 code<br/>
    - Solution<br/>
        1) memory 할당/해지를 user에게 위임. 
           미리 NODE 로 배열선언하여 stack에 할당해둔다. 

>※ Stack vs. Heap
Memory 영역 (code/data/stack/heap)
 - code: code, function, control statement
 - data: global variable, static
 - heap: dynamic
 - stack: local variable, parameter (매개변수)

<img width="400" src="https://t1.daumcdn.net/cfile/tistory/2542C23C57166B3135" alt="memory" title="Memory domain">



```