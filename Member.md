Breakdown of the `Member` class for the library management system, which manages library members, including their creation, displaying member details, and selecting membership types.

### Class and Attributes
- **Class Declaration**: `public class Member` defines the `Member` class.
- **Attributes**:
  - `name`: The name of the member.
  - `membershipID`: A unique identifier for the member.
  - `membershipType`: The type of membership (e.g., Child, Student).
- **Static List**: `static ArrayList<Member> memberList` stores all member instances.

### Constructor
- **Constructor**: Initializes a new `Member` object with the provided `name`, `membershipID`, and `membershipType`.

### Getters and Setters
- The class provides getter and setter methods for the attributes `name`, `membershipID`, and `membershipType`.

### String Representation
- **`toString()`**: This method returns a formatted string representation of the member, including their name, membership ID, and type.

### Member ID Generation
- **`generateMemberID()`**: This static method generates a random membership ID between 0 and 100, ensuring it is unique within `memberList`.

### Membership Type Selection
- **`selectMembershipType(Scanner scanner)`**: This static method prompts the user to select a membership type from a predefined list. It continues to prompt until a valid choice (1-4) is made, returning the selected membership type as a string.

### Creating a New Member
- **`createMember()`**: This static method allows the user to create a new member:
  - It prompts for the member's name.
  - It generates a unique membership ID.
  - It allows the user to select a membership type.
  - It creates a new `Member` instance and adds it to `memberList`, then displays confirmation.

### Viewing All Members
- **`viewAllMembers()`**: This static method checks the number of registered members. If there are no members, it prints an error message; otherwise, it lists all members in `memberList`.

### Summary
The `Member` class provides essential functionality to manage library members within the library management system. It supports creating members, selecting their membership types, and viewing all registered members. The use of an `ArrayList` allows for dynamic management of member records, making the class an integral part of the system's functionality.