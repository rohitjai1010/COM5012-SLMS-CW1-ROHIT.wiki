# Test Strategy

## Testing Approach

The system was tested using multiple scenarios to ensure all requirements work correctly.

---

## Test Cases

| Test Case | Action | Expected Result |
|-----------|--------|----------------|
Search Book | Search by title | Book displayed |
Borrow Book | Borrow available book | Status becomes Borrowed |
Borrow Limit | Borrow 6th book | System blocks action |
Return Book | Return borrowed book | Status becomes Available |
Reserve Book | Reserve borrowed book | Reservation created |
Overdue Report | Borrow beyond due date | Listed as overdue |

---

## Edge Cases

- Borrow when limit reached
- Reserve already reserved book
- Return book not borrowed by member
- Remove book currently borrowed