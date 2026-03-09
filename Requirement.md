# Requirements

## Functional Requirements

### FR1 – Login
The system allows users to log in as a Member or Librarian through a menu interface.

### FR2 – Search Books
Members can search for books by title or author and view their availability.

### FR3 – Borrow Book
Members can borrow books if:
- The book is available
- The member has borrowed fewer than 5 books

The system sets a due date of 14 days.

### FR4 – Return Book
Members can return books they borrowed. The system updates the book status accordingly.

### FR5 – Reserve Book
Members can reserve a borrowed book. Reservations expire after 3 days.

### FR6 – Add Book
Librarians can add new books to the library.

### FR7 – Remove Book
Librarians can remove books that are not currently borrowed.

### FR8 – Overdue Report
Librarians can generate a report listing overdue books.

---

## Non-Functional Requirements

### NFR1 – Object-Oriented Design
The system must demonstrate:
- Inheritance
- Encapsulation
- Polymorphism

### NFR2 – Performance
System actions should respond quickly for small datasets.

### NFR3 – Usability
The system should provide a clear console menu and meaningful error messages.