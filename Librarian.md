Breakdown of the `Librarian` class that is part of the library management system. The class handles librarian records, including creating new librarians and displaying a list of all registered librarians. Here’s a breakdown of the code:

### Class and Attributes
- **Class Declaration**: `public class Librarian` defines the `Librarian` class.
- **Attributes**:
  - `name`: The name of the librarian.
  - `employeeID`: A unique identifier for the librarian.
  - `shift`: (not currently used but could be for future functionality).
- **Static List**: `static ArrayList<Librarian> librarianList` is used to store instances of `Librarian`.

### Constructor
- **Constructor**: The constructor initializes a new `Librarian` object with the given `name` and `employeeID`.

### Getters and Setters
- The class provides getter and setter methods for `name` and `employeeID`, allowing controlled access and modification.

### String Representation
- **`toString()`**: This method returns a formatted string that represents the librarian, including their name and employee ID.

### Viewing All Librarians
- **`viewAllLibrarians()`**: This static method checks the size of `librarianList`. If there are no librarians, it prints an error message; otherwise, it iterates through the list and prints the details of each librarian.

### Creating a New Librarian
- **`createLibrarian()`**: This static method interacts with the user to gather the new librarian's name. It generates a random employee ID between 0 and 100 using the `Random` class. After creating a new `Librarian` instance, it adds this instance to `librarianList` and prints a confirmation message.

### Summary
The `Librarian` class provides a structured way to manage librarian records within a library management system. It includes functionality for adding new librarians and viewing the list of existing librarians. The use of an `ArrayList` allows dynamic management of librarian instances during the program's execution.