### **Advanced Linked Lists** 🔗  

Linked lists are versatile data structures that allow dynamic memory allocation and efficient insertion/deletion. Advanced concepts include different types of linked lists and their specific use cases.

---

### **1. Types of Linked Lists**  

#### **1.1. Singly Linked List (SLL)**  
- Each node has data and a pointer to the next node.  
- Traversal is unidirectional.  

**Structure**:  
```c
struct Node {
    int data;
    struct Node *next;
};
```

**Basic Operations**:  
- Insert at head, tail, or a specific position.  
- Traverse the list using a loop.  

---

#### **1.2. Doubly Linked List (DLL)**  
- Each node has pointers to both the previous and next nodes.  
- Supports bidirectional traversal.  

**Structure**:  
```c
struct Node {
    int data;
    struct Node *prev;
    struct Node *next;
};
```

**Advantages**:  
- Easy to traverse backward.  
- Faster deletion (direct access to the previous node).  

**Example DLL Traversal**:  
```c
void traverse(struct Node *head) {
    struct Node *temp = head;
    while (temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->next;
    }
}
```

---

#### **1.3. Circular Linked List (CLL)**  
- The last node points to the first node, forming a circular structure.  
- Can be singly or doubly linked.  

**Structure**:  
```c
struct Node {
    int data;
    struct Node *next;
};
```

**Use Case**:  
- Round-robin scheduling.  

**Example**:  
```c
void traverseCircular(struct Node *head) {
    struct Node *temp = head;
    do {
        printf("%d ", temp->data);
        temp = temp->next;
    } while (temp != head);
}
```

---

#### **1.4. Multi-Level or Skip Lists**  
- Nodes have multiple pointers at different levels, enabling faster search operations.  
- Commonly used in databases for indexing.  

**Structure**:  
```c
struct Node {
    int data;
    struct Node *next;
    struct Node *skip; // Pointer to skip multiple nodes.
};
```

---

### **2. Advanced Operations on Linked Lists**  

#### **2.1. Reversing a Linked List**  

**Singly Linked List Reversal**:  
```c
struct Node* reverse(struct Node *head) {
    struct Node *prev = NULL, *current = head, *next = NULL;
    while (current != NULL) {
        next = current->next;
        current->next = prev;
        prev = current;
        current = next;
    }
    return prev;
}
```

**Doubly Linked List Reversal**:  
```c
struct Node* reverseDLL(struct Node *head) {
    struct Node *temp = NULL;
    struct Node *current = head;
    while (current != NULL) {
        temp = current->prev;
        current->prev = current->next;
        current->next = temp;
        current = current->prev;
    }
    return (temp != NULL) ? temp->prev : NULL;
}
```

---

#### **2.2. Detecting and Removing Cycles in a Linked List**  

**Floyd’s Cycle Detection Algorithm**:  
- Uses two pointers: a slow pointer (moves one step) and a fast pointer (moves two steps).  
- If they meet, a cycle exists.  

**Implementation**:  
```c
int detectCycle(struct Node *head) {
    struct Node *slow = head, *fast = head;
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            return 1; // Cycle detected
        }
    }
    return 0; // No cycle
}
```

---

#### **2.3. Merging Two Sorted Linked Lists**  

**Example**:  
```c
struct Node* mergeSortedLists(struct Node *l1, struct Node *l2) {
    if (l1 == NULL) return l2;
    if (l2 == NULL) return l1;

    if (l1->data < l2->data) {
        l1->next = mergeSortedLists(l1->next, l2);
        return l1;
    } else {
        l2->next = mergeSortedLists(l1, l2->next);
        return l2;
    }
}
```

---

### **3. Memory Management in Linked Lists**  

- Efficiently allocate and deallocate memory using `malloc` and `free`.  
- Prevent memory leaks by freeing nodes after deletion.  

**Example of Safe Deletion**:  
```c
void deleteList(struct Node **head_ref) {
    struct Node *current = *head_ref;
    struct Node *next;

    while (current != NULL) {
        next = current->next;
        free(current);
        current = next;
    }

    *head_ref = NULL; // Reset the head pointer
}
```

---

### **4. Applications of Advanced Linked Lists**  

1. **Skip Lists**:  
   - Used in database indexing and search algorithms.  

2. **Circular Lists**:  
   - Implementing queues (e.g., CPU scheduling).  

3. **DLL in Navigation**:  
   - Used in undo/redo functionality.  

4. **Reversing Nodes in K-Groups**:  
   - For batch processing of data.

---

### **5. Example: Implementing a Doubly Linked List**  

```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node *prev;
    struct Node *next;
};

// Function to add a new node at the end
struct Node* append(struct Node *head, int data) {
    struct Node *newNode = (struct Node *)malloc(sizeof(struct Node));
    struct Node *temp = head;
    newNode->data = data;
    newNode->prev = NULL;
    newNode->next = NULL;

    if (head == NULL) {
        return newNode;
    }

    while (temp->next != NULL) {
        temp = temp->next;
    }

    temp->next = newNode;
    newNode->prev = temp;
    return head;
}

// Function to display the list
void display(struct Node *head) {
    struct Node *temp = head;
    while (temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->next;
    }
    printf("\n");
}

// Main Function
int main() {
    struct Node *head = NULL;

    head = append(head, 10);
    head = append(head, 20);
    head = append(head, 30);

    printf("Doubly Linked List: ");
    display(head);

    return 0;
}
```

**Output**:  
```
Doubly Linked List: 10 20 30
```

---

### **Conclusion**  

Advanced linked lists extend the basic concepts to solve more complex problems, such as bidirectional traversal, cyclic data structures, and efficient search. Mastering these advanced types prepares you for tackling real-world challenges in data management and algorithm design.  