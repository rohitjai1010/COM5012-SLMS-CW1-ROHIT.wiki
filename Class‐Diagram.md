# UML Class Diagram

The system is designed using Object-Oriented principles.

## Main Classes

### User (Base Class)
Attributes:
- id
- name

Methods:
- getId()
- getName()
- role()

---

### Member (Derived from User)

Attributes:
- borrowedBookIds

Methods:
- addBorrowed()
- removeBorrowed()
- showBorrowed()

---

### Librarian (Derived from User)

Methods:
- role()

---

### Book

Attributes:
- id
- title
- author
- status
- borrowerId
- dueDate
- reservedBy
- reservationExpiry

Methods:
- borrow()
- returnBook()
- reserve()
- isOverdue()

---

### Library

Attributes:
- books

Methods:
- addBook()
- removeBook()
- borrowBook()
- returnBook()
- reserveBook()
- searchBook()
- overdueReport()

---

## OOP Concepts Demonstrated

Inheritance:
User → Member, Librarian

Encapsulation:
Private attributes with controlled access through methods.

Polymorphism:
Virtual role() function overridden in Member and Librarian classes.