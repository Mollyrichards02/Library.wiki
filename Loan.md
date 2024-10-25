Breakdown of the `Loan` class that is part of the library management system. The class manages the loaning of books to members, including creating new loans and displaying existing loans. Here’s a detailed breakdown of the code:

### Class and Attributes
- **Class Declaration**: `public class Loan` defines the `Loan` class.
- **Attributes**:
  - `loanID`: A unique identifier for each loan.
  - `bookTitle`: The title of the loaned book.
  - `memberName`: The name of the member who has borrowed the book (static).
  - `dueDate`: The date when the book is due for return.
  - `BookID`: The ID of the loaned book.
- **Static List**: `static ArrayList<Loan> loanList` stores all loan instances.

### Constructor
- **Constructor**: Initializes a new `Loan` object with its attributes and calculates the due date using `calculateDueDate()`.

### Viewing All Loans
- **`viewAllLoans()`**: This static method checks the number of loans in `loanList`. If there are no loans, it prints an error message; otherwise, it displays the details of all loans.

### Getters and Setters
- The class includes getter and setter methods for various attributes like `loanID`, `bookTitle`, `memberName`, `dueDate`, and `BookID`.

### String Representation
- **`toString()`**: Returns a formatted string representation of the loan, including the loan ID, book ID, title, member name, and due date.

### Due Date Calculation
- **`calculateDueDate()`**: This private method calculates the due date for the loan, set to 14 days from the current date.

### Loan ID Generation
- **`generateLoanID()`**: This static method generates a random loan ID between 0 and 100, ensuring that it does not already exist in `loanList`.

### Book and Member Selection
- **`selectedBook(Scanner scanner)`**: Prompts the user to select a book by its ID and returns the selected `Book` object.
- **`selectMember(Scanner scanner)`**: Prompts the user to select a member by their membership ID and returns the selected `Member` object.

### Creating a New Loan
- **`createLoan()`**: This static method allows the user to create a new loan:
  - It checks if there are available books and registered members.
  - It lists available books and prompts the user to select one.
  - It lists members and prompts the user to select one.
  - If valid selections are made, it creates a new `Loan` instance, adds it to `loanList`, marks the selected book as on loan, and associates it with the member.
  - It handles input mismatches and unexpected exceptions gracefully.

### Summary
The `Loan` class provides functionality to manage book loans within a library system. It includes methods for creating loans, selecting books and members, and viewing all active loans. The class utilizes lists and random ID generation to handle dynamic interactions in a library environment, making it an essential component of the system.