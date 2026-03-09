# Pseudocode

## Main Program

START

Create library  
Add sample books  
Create demo users  

WHILE user not exit
    Show login menu
    IF member login
        Open member menu
    ELSE IF librarian login
        Open librarian menu
END WHILE

END

---

## Borrow Book

IF member borrowed books < 5
    IF book status is Available
        Set book status = Borrowed
        Set due date = today + 14 days
        Add book to member borrowed list
    ELSE
        Display "Book not available"
END IF

---

## Return Book

IF member is borrower
    Remove book from member list
    IF reservation exists
        Set status = Reserved
    ELSE
        Set status = Available
END IF

---

## Reserve Book

IF book status = Borrowed
    Set reservedBy = member
    Set reservationExpiry = today + 3 days
END IF