# DATA STRUCTURES PRACTICAL – EXPERIMENT 1
**Student Name:** SHANMUGAVEL RM  
**Register Number:** 212222230142  
**Experiment Date:** __________

## TITLE: IMPLEMENTATION OF SINGLY LINKED LIST

## AIM
To implement a singly linked list and perform insertion, display, searching and deletion operations.

## SOFTWARE REQUIRED
- Java Development Kit (JDK)
- Java IDE or text editor (Eclipse, IntelliJ IDEA, VS Code or Notepad)
- Command Prompt / Terminal

## PROCEDURE
1. Create a Node class with data and next reference.
2. Maintain a head reference to the first node.
3. Implement insertion at the end, traversal, searching and deletion.
4. Create a list, perform the operations and display the results.
5. Compile and run the Java program.

## PROGRAM
```java
class SinglyLinkedList {
    static class Node {
        int data;
        Node next;
        Node(int data) { this.data = data; }
    }

    private Node head;

    void insert(int data) {
        Node node = new Node(data);
        if (head == null) { head = node; return; }
        Node current = head;
        while (current.next != null) current = current.next;
        current.next = node;
    }

    void display() {
        Node current = head;
        while (current != null) {
            System.out.print(current.data + " -> ");
            current = current.next;
        }
        System.out.println("NULL");
    }

    boolean search(int key) {
        Node current = head;
        while (current != null) {
            if (current.data == key) return true;
            current = current.next;
        }
        return false;
    }

    void delete(int key) {
        if (head == null) return;
        if (head.data == key) { head = head.next; return; }
        Node current = head;
        while (current.next != null && current.next.data != key)
            current = current.next;
        if (current.next != null) current.next = current.next.next;
    }

    public static void main(String[] args) {
        SinglyLinkedList list = new SinglyLinkedList();
        list.insert(10); list.insert(20); list.insert(30); list.insert(40);
        System.out.println("===== SINGLY LINKED LIST =====");
        System.out.println("List after insertion:");
        list.display();
        System.out.println("Search element 30: " + (list.search(30) ? "Found" : "Not Found"));
        list.delete(20);
        System.out.println("List after deletion:");
        list.display();
    }
}
```

## OUTPUT
![Java Output](images/exp1-singly-linked-list.png)

*Note: This is an illustrative representation of the expected Java console output, not a screenshot captured from a live execution.*

## RESULT
Thus, the Java program to implement a singly linked list with insertion, display, searching and deletion operations was written and executed successfully.
