Welcome to the linked-list-basics-in-c wiki!
All basic operations of linked list
#include <stdio.h>
#include <stdlib.h>

// Node structure to represent a node of the linked list.
struct Node {
    int data;
    struct Node* next;
};

// Linked list structure to implement a linked list.
struct LinkedList {
    struct Node* head;
};

// Function to delete the node at a given position.
void deleteNode(struct LinkedList* list, int nodeOffset) {
    struct Node *temp1 = list->head, *temp2 = NULL;
    int ListLen = 0;

    if (list->head == NULL) {
        printf("List empty.\n");
        return;
    }

    // Find the length of the linked list.
    while (temp1 != NULL) {
        temp1 = temp1->next;
        ListLen++;
    }

    // Check if the position to be deleted is greater than the length of the linked list.
    if (ListLen < nodeOffset) {
        printf("Index out of range\n");
        return;
    }

    temp1 = list->head;

    // Deleting the head.
    if (nodeOffset == 1) {
        // Update the head
        list->head = list->head->next;
        free(temp1);
        return;
    }

    // Traverse the list to find the node to be deleted.
    while (nodeOffset-- > 1) {
        // Update temp2
        temp2 = temp1;

        // Update temp1
        temp1 = temp1->next;
    }

    // Change the next pointer of the previous node.
    temp2->next = temp1->next;

    // Delete the node
    free(temp1);
}

// Function to insert a new node.
void insertNode(struct LinkedList* list, int data) {
    // Create the new Node.
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->next = NULL;

    // Assign to head
    if (list->head == NULL) {
        list->head = newNode;
        return;
    }

    // Traverse till end of list
    struct Node* temp = list->head;
    while (temp->next != NULL) {
        // Update temp
        temp = temp->next;
    }

    // Insert at the last.
    temp->next = newNode;
}

// Function to print the nodes of the linked list.
void printList(struct LinkedList* list) {
    struct Node* temp = list->head;

    // Check for empty list.
    if (list->head == NULL) {
        printf("List empty\n");
        return;
    }

    // Traverse the list.
    while (temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->next;
    }
}

int main() {
    struct LinkedList list;
    list.head = NULL;

    // Inserting nodes
    insertNode(&list, 1);
    insertNode(&list, 2);
    insertNode(&list, 3);
    insertNode(&list, 4);

    printf("Elements of the list are: ");

  	printList(&list);
  	printf("\n");

  	deleteNode(&list, 2);

    printf("Elements of the list are: ");
  	printList(&list);
	return 0;
}






//insert first
/* Given a reference (pointer to pointer) to the head of a
   list
   and an int,  inserts a new node on the front of the list.
 */
void push(struct Node** head_ref, int new_data)
{
    /* 1. allocate node */
    struct Node* new_node
        = (struct Node*)malloc(sizeof(struct Node));

    /* 2. put in the data  */
    new_node->data = new_data;

    /* 3. Make next of new node as head */
    new_node->next = (*head_ref);

    /* 4. move the head to point to the new node */
    (*head_ref) = new_node;
}





/* Given a reference (pointer to pointer) to the head
   of a list and an int, appends a new node at the end  */
void append(struct Node** head_ref, int new_data)
{
    /* 1. allocate node */
    struct Node* new_node
        = (struct Node*)malloc(sizeof(struct Node));

    struct Node* last = *head_ref; /* used in step 5*/

    /* 2. put in the data  */
    new_node->data = new_data;

    /* 3. This new node is going to be the last node, so
       make next of it as NULL*/
    new_node->next = NULL;

    /* 4. If the Linked List is empty, then make the new
     * node as head */
    if (*head_ref == NULL) {
        *head_ref = new_node;
        return;
    }

    /* 5. Else traverse till the last node */
    while (last->next != NULL)
        last = last->next;

    /* 6. Change the next of last node */
    last->next = new_node;
    return;
}






//insert at any position
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* next;
};

int size = 0;

struct Node* getNode(int data) {
    struct Node* newNode = (struct Node*) malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->next = NULL;
    return newNode;
}

void insertPos(struct Node** current, int pos, int data) {
    if (pos < 1 || pos > size + 1) {
        printf("Invalid position!\n");
    }
    else {
        while (pos--) {
            if (pos == 0) {
                struct Node* temp = getNode(data);
                temp->next = *current;
                *current = temp;
            }
            else {
                current = &(*current)->next;
            }
        }
        size++;
    }
}

void printList(struct Node* head) {
    while (head != NULL) {
        printf(" %d", head->data);
        head = head->next;
    }
    printf("\n");
}

int main() {
    struct Node* head = NULL;
    head = getNode(3);
    head->next = getNode(5);
    head->next->next = getNode(8);
    head->next->next->next = getNode(10);
    size = 4;
    printf("Linked list before insertion: ");
    printList(head);
    int data = 12, pos = 3;
    insertPos(&head, pos, data);
    printf("Linked list after insertion of 12 at position 3: ");
    printList(head);
    data = 1, pos = 1;
    insertPos(&head, pos, data);
    printf("Linked list after insertion of 1 at position 1: ");
    printList(head);
    data = 15, pos = 7;
    insertPos(&head, pos, data);
    printf("Linked list after insertion of 15 at position 7: ");
    printList(head);
    return 0;
}



//delete at first
#include <stdio.h>
#include <stdlib.h>

/* Link list node */
struct Node {
    int data;
    struct Node* next;
};

/* Function to remove the first node
   of the linked list */
struct Node* removeFirstNode(struct Node* head)
{
    if (head == NULL)
        return NULL;

    // Move the head pointer to the next node
    struct Node* temp = head;
    head = head->next;

    free(temp);

    return head;
}

// Function to push node at head
void push(struct Node** head_ref, int new_data)
{
    struct Node* new_node = (struct Node*) malloc(sizeof(struct Node));
    new_node->data = new_data;
    new_node->next = (*head_ref);
    (*head_ref) = new_node;
}

// Driver code
int main()
{
    /* Start with the empty list */
    struct Node* head = NULL;

    /* Use push() function to construct
       the below list 8 -> 23 -> 11 -> 29 -> 12 */
    push(&head, 12);
    push(&head, 29);
    push(&head, 11);
    push(&head, 23);
    push(&head, 8);

    head = removeFirstNode(head);
    for (struct Node* temp = head; temp != NULL; temp = temp->next)
        printf("%d ", temp->data);

    return 0;
}

//delete last
#include<stdio.h>
#include<stdlib.h>

struct node {
  int data;
  struct node *next;
};

void removeLastNode(struct node** head_ref) {
  struct node* current = *head_ref;
  if (current == NULL) {
    return;
  }
  if (current->next == NULL) {
    free(current);
    *head_ref = NULL;
    return;
  }
  while (current->next->next != NULL) {
    current = current->next;
  }
  free(current->next);
  current->next = NULL;
}

int main() {
  /* code to test the removeLastNode function */
  return 0;
}




// Iterative C program to search an element
// in the linked list
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>

/* Link list node */
struct Node {
    int key;
    struct Node* next;
};

/* Given a reference (pointer to pointer) to the head
  of a list and an int, push a new node on the front
  of the list. */
void push(struct Node** head_ref, int new_key)
{
    /* allocate node */
    struct Node* new_node
        = (struct Node*)malloc(sizeof(struct Node));

    /* put in the key  */
    new_node->key = new_key;

    /* link the old list of the new node */
    new_node->next = (*head_ref);

    /* move the head to point to the new node */
    (*head_ref) = new_node;
}

/* Checks whether the value x is present in linked list */
bool search(struct Node* head, int x)
{
    struct Node* current = head; // Initialize current
    while (current != NULL) {
        if (current->key == x)
            return true;
        current = current->next;
    }
    return false;
}

/* Driver code*/
int main()
{
    /* Start with the empty list */
    struct Node* head = NULL;
    int x = 21;

    /* Use push() to construct below list
     14->21->11->30->10  */
    push(&head, 10);
    push(&head, 30);
    push(&head, 11);
    push(&head, 21);
    push(&head, 14);

      // Function call
    search(head, 21) ? printf("Yes") : printf("No");
    return 0;
}













// Iterative C program to reverse a linked list
#include <stdio.h>
#include <stdlib.h>

/* Link list node */
struct Node {
    int data;
    struct Node* next;
};

/* Function to reverse the linked list */
static void reverse(struct Node** head_ref)
{
    struct Node* prev = NULL;
    struct Node* current = *head_ref;
    struct Node* next = NULL;
    while (current != NULL) {
        // Store next
        next = current->next;

        // Reverse current node's pointer
        current->next = prev;

        // Move pointers one position ahead.
        prev = current;
        current = next;
    }
    *head_ref = prev;
}

/* Function to push a node */
void push(struct Node** head_ref, int new_data)
{
    struct Node* new_node
        = (struct Node*)malloc(sizeof(struct Node));
    new_node->data = new_data;
    new_node->next = (*head_ref);
    (*head_ref) = new_node;
}

/* Function to print linked list */
void printList(struct Node* head)
{
    struct Node* temp = head;
    while (temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->next;
    }
}

/* Driver code*/
int main()
{
    /* Start with the empty list */
    struct Node* head = NULL;

    push(&head, 20);
    push(&head, 4);
    push(&head, 15);
    push(&head, 85);

    printf("Given linked list\n");
    printList(head);
    reverse(&head);
    printf("\nReversed linked list \n");
    printList(head);
    getchar();
}











//doubly linked listy
// C program to implement all functions
// used in Doubly Linked List

#include <stdio.h>
#include <stdlib.h>
int i = 0;

// Node for Doubly Linked List
typedef struct node {
    int key;
    struct node* prev;
    struct node* next;

} node;

// Head, Tail, first & temp Node
node* head = NULL;
node* first = NULL;
node* temp = NULL;
node* tail = NULL;

// Function to add a node in the
// Doubly Linked List
void addnode(int k)
{

    // Allocating memory
    // to the Node ptr
    node* ptr
        = (node*)malloc(sizeof(node));

    // Assign Key to value k
    ptr->key = k;

    // Next and prev pointer to NULL
    ptr->next = NULL;
    ptr->prev = NULL;

    // If Linked List is empty
    if (head == NULL) {
        head = ptr;
        first = head;
        tail = head;
    }

    // Else insert at the end of the
    // Linked List
    else {
        temp = ptr;
        first->next = temp;
        temp->prev = first;
        first = temp;
        tail = temp;
    }

    // Increment for number of Nodes
    // in the Doubly Linked List
    i++;
}

// Function to traverse the Doubly
// Linked List
void traverse()
{
    // Nodes points towards head node
    node* ptr = head;

    // While pointer is not NULL,
    // traverse and print the node
    while (ptr != NULL) {

        // Print key of the node
        printf("%d ", ptr->key);
        ptr = ptr->next;
    }

    printf("\n");
}

// Function to insert a node at the
// beginning of the linked list
void insertatbegin(int k)
{

    // Allocating memory
    // to the Node ptr
    node* ptr
        = (node*)malloc(sizeof(node));

    // Assign Key to value k
    ptr->key = k;

    // Next and prev pointer to NULL
    ptr->next = NULL;
    ptr->prev = NULL;

    // If head is NULL
    if (head == NULL) {
        first = ptr;
        first = head;
        tail = head;
    }

    // Else insert at beginning and
    // change the head to current node
    else {
        temp = ptr;
        temp->next = head;
        head->prev = temp;
        head = temp;
    }
    i++;
}

// Function to insert Node at end
void insertatend(int k)
{

    // Allocating memory
    // to the Node ptr
    node* ptr
        = (node*)malloc(sizeof(node));

    // Assign Key to value k
    ptr->key = k;

    // Next and prev pointer to NULL
    ptr->next = NULL;
    ptr->prev = NULL;

    // If head is NULL
    if (head == NULL) {
        first = ptr;
        first = head;
        tail = head;
    }

    // Else insert at the end
    else {
        temp = ptr;
        temp->prev = tail;
        tail->next = temp;
        tail = temp;
    }
    i++;
}

// Function to insert Node at any
// position pos
void insertatpos(int k, int pos)
{

    // For Invalid Position
    if (pos < 1 || pos > i + 1) {
        printf("Please enter a"
               " valid position\n");
    }

    // If position is at the front,
    // then call insertatbegin()
    else if (pos == 1) {
        insertatbegin(k);
    }

    // Position is at length of Linked
    // list + 1, then insert at the end
    else if (pos == i + 1) {
        insertatend(k);
    }

    // Else traverse till position pos
    // and insert the Node
    else {
        node* src = head;

        // Move head pointer to pos
        while (pos--) {
            src = src->next;
        }

        // Allocate memory to new Node
        node **da, **ba;
        node* ptr
            = (node*)malloc(
                sizeof(node));
        ptr->next = NULL;
        ptr->prev = NULL;
        ptr->key = k;

        // Change the previous and next
        // pointer of the nodes inserted
        // with previous and next node
        ba = &src;
        da = &(src->prev);
        ptr->next = (*ba);
        ptr->prev = (*da);
        (*da)->next = ptr;
        (*ba)->prev = ptr;
        i++;
    }
}

// Function to delete node at the
// beginning of the list
void delatbegin()
{
    // Move head to next and
    // decrease length by 1
    head = head->next;
    i--;
}

// Function to delete at the end
// of the list
void delatend()
{
    // Mode tail to the prev and
    // decrease length by 1
    tail = tail->prev;
    tail->next = NULL;
    i--;
}

// Function to delete the node at
// a given position pos
void delatpos(int pos)
{

    // If invalid position
    if (pos < 1 || pos > i + 1) {
        printf("Please enter a"
               " valid position\n");
    }

    // If position is 1, then
    // call delatbegin()
    else if (pos == 1) {
        delatbegin();
    }

    // If position is at the end, then
    // call delatend()
    else if (pos == i) {
        delatend();
    }

    // Else traverse till pos, and
    // delete the node at pos
    else {
        // Src node to find which
        // node to be deleted
        node* src = head;
        pos--;

        // Traverse node till pos
        while (pos--) {
            src = src->next;
        }

        // previous and after node
        // of the src node
        node **pre, **aft;
        pre = &(src->prev);
        aft = &(src->next);

        // Change the next and prev
        // pointer of pre and aft node
        (*pre)->next = (*aft);
        (*aft)->prev = (*pre);

        // Decrease the length of the
        // Linked List
        i--;
    }
}

// Driver Code
int main()
{
    // Adding node to the linked List
    addnode(2);
    addnode(4);
    addnode(9);
    addnode(1);
    addnode(21);
    addnode(22);

    // To print the linked List
    printf("Linked List: ");
    traverse();

    printf("\n");

    // To insert node at the beginning
    insertatbegin(1);
    printf("Linked List after"
           " inserting 1 "
           "at beginning: ");
    traverse();

    // To insert at the end
    insertatend(0);
    printf("Linked List after "
           "inserting 0 at end: ");
    traverse();

    // To insert Node with
    // value 44 after 3rd Node
    insertatpos(44, 3);
    printf("Linked List after "
           "inserting 44 "
           "after 3rd Node: ");
    traverse();

    printf("\n");

    // To delete node at the beginning
    delatbegin();
    printf("Linked List after "
           "deleting node "
           "at beginning: ");
    traverse();

    // To delete at the end
    delatend();
    printf("Linked List after "
           "deleting node at end: ");
    traverse();

    // To delete Node at position 5
    printf("Linked List after "
           "deleting node "
           "at position 5: ");
    delatpos(5);
    traverse();

    return 0;
}



