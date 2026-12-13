
# 🧮 Arbitrary Precision Calculator (APC) Using C

## 📌 Project Overview

The Arbitrary Precision Calculator (APC) is a C programming project developed to perform arithmetic operations on large integers that exceed the storage limits of standard built-in data types such as int and long.

The project uses a Doubly Linked List (DLL) to represent and process large numbers digit by digit. Each node stores an individual digit along with pointers to the previous and next nodes, allowing efficient traversal in both directions.

The calculator accepts operands and an arithmetic operator through command-line arguments, validates the inputs, converts the numbers into linked-list representations, performs the required arithmetic operation, and displays the result.

## ⚙️ Key Features

• Large Number Representation: Stores large integers using a Doubly Linked List instead of relying on standard integer data types.

• Command-Line Input: Accepts two operands and an arithmetic operator through command-line arguments.

• Input Validation: Validates the number of arguments, arithmetic operators, operand digits, and input formats.

• Addition: Performs digit-by-digit addition using carry propagation.

• Subtraction: Performs digit-by-digit subtraction using borrow handling.

• Multiplication: Implements multiplication using partial products and repeated addition.

• Division: Implements division using repeated subtraction to calculate the quotient and remainder.

• Sign Handling: Handles positive and negative operands during arithmetic operations.

• Result Management: Stores the calculated result in a separate Doubly Linked List.

• Division by Zero Validation: Prevents invalid division operations when the divisor is zero.

## 🛠️ Technical Implementation

The project follows modular programming principles, with separate functions responsible for validation, number conversion, arithmetic operations, and result display.

### 1. Command-Line Argument Validation

• Accepts operands and operators in the format: ./apc operand1 operator operand2.

• Validates the number of command-line arguments.

• Checks whether the operator is valid (+, -, *, /).

• Validates operand characters and handles optional positive and negative signs.

### 2. Number Conversion

• Converts each operand from a command-line string into individual digits.

• Uses the digit_to_list() function to insert digits into a Doubly Linked List.

• Maintains separate head and tail pointers for both operands.

### 3. Arithmetic Operations

• Addition: Traverses both linked lists from tail to head, adds corresponding digits, manages carry, and inserts result digits at the beginning of the result list.

• Subtraction: Performs digit-by-digit subtraction from right to left, handles borrowing, and constructs the result using a Doubly Linked List.

• Multiplication: Uses partial products, digit multiplication, positional shifting, and addition to calculate the final result.

• Division: Uses a partial dividend and repeated subtraction to determine quotient digits while maintaining the final remainder.

### 4. Result Representation

• Stores arithmetic results
