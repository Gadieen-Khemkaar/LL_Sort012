# Segregate 0s, 1s, and 2s in a Linked List

This repository contains a simple C++ implementation to segregate a singly linked list containing nodes with data values of only 0, 1, or 2. The goal is to rearrange the nodes so that all 0s appear first, followed by 1s, then 2s.

## 📌 Problem Statement

Given a linked list consisting of only 0s, 1s, and 2s, write a function to sort the list. The relative order of nodes is not required to be maintained.

## 🧠 Approach

The solution uses **counting sort**. It works in two passes:

1. Traverse the list to count the number of 0s, 1s, and 2s.
2. Traverse the list again and overwrite the node values accordingly.

This method **does not require modifying pointers** or creating new nodes.

## 💻 Code Snippet

```cpp
struct Node {
    int data;
    Node* next;
    Node(int x) : data(x), next(NULL) {}
};

class Solution {
public:
    Node* segregate(Node* head) {
        int count0 = 0, count1 = 0, count2 = 0;
        Node* temp = head;

        while (temp) {
            if (temp->data == 0) count0++;
            else if (temp->data == 1) count1++;
            else count2++;
            temp = temp->next;
        }

        temp = head;
        while (count0--) { temp->data = 0; temp = temp->next; }
        while (count1--) { temp->data = 1; temp = temp->next; }
        while (count2--) { temp->data = 2; temp = temp->next; }

        return head;
    }
};
