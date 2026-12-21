# Library Book Search and Borrowing System

A beginner-friendly Python project based on the Magna Data Center of Excellence
Course 1.1 — Unit II use case.

## Features
1. Add a book and reject duplicate book IDs.
2. View all books.
3. Search for a book using its ID.
4. Add borrowing requests and process them in arrival order.
5. View recent search history and go back to a previous search.
6. Display book titles as a linked list.
7. Display books grouped by category.
8. Generate and search 10,000 sample book records.

## Data structures used
- **Dictionary:** stores book details and searches by book ID.
- **Set:** prevents duplicate book IDs.
- **Queue (`deque`):** processes borrowing requests FIFO.
- **Stack (Python list):** stores search history and supports Back.
- **Linked list:** connects book-title nodes.
- **Tree-like hierarchy:** groups titles under categories.

## How to run
1. Install Python 3.
2. Download `library_system.py`.
3. Open a terminal in the file's folder.
4. Run:

```bash
python library_system.py
```

On some systems, use `python3 library_system.py`.

## Sample output

```text
===================================
 LIBRARY BOOK SEARCH AND BORROWING
===================================

1. Add Book
2. View All Books
3. Search Book by ID
4. Add Borrowing Request
5. Process First Borrowing Request
6. View Search History / Back
7. Display Linked List
8. Display Book Categories
9. Test 10,000 Books
10. Exit
Enter your choice: 3
Enter book ID to search: BK102

Book found!
ID: BK102
Title: The Lost Key
Author: M. Shah
Category: Fiction
Status: Available

Enter your choice: 7

--- BOOK TITLES LINKED LIST ---
Python Basics -> The Lost Key -> World History -> End

Enter your choice: 8

--- BOOK CATEGORIES ---
Library
  Science
    - Python Basics
  Fiction
    - The Lost Key
  History
    - World History

Enter your choice: 9
Total books: 10000
Search result: Book 9999

Enter your choice: 10
Thank you for using Library System!
```

## Notes
- The three starting books are sample records.
- Books added while the program is running are kept in memory only.
  They are not saved after the program exits.
- This is an educational project, not a complete production library system.
