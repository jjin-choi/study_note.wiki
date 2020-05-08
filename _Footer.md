
§ Linked List
=============

□ Basic structure
-----------------
> first blockqute
>> second 

```python
# node
typedef struct _node
{
   int data;
   struct _node *next;
} NODE;

# global variable. 전체 Linked List의 head 
NODE *head; 

# insert function
void insert_data(int data)
{
   NODE *temp;
   temp = (NODE*)malloc(sizeof(NODE));
   temp->data = data;
   temp->next = head;
   head = temp;
}
```
