# Simple Calculator

A command-line calculator application written in Python that performs basic arithmetic operations.A basic Python terminal calculator for addition, subtraction, multiplication, and division.

## Features

- **Addition (+)**: Add two numbers
- **Subtraction (-)**: Subtract two numbers
- **Multiplication (*)**: Multiply two numbers
- **Division (/)**: Divide two numbers
- **Error Handling**: 
  - Prevents division by zero
  - Validates numeric input
  - Handles invalid operation selection

## Requirements

- Python 3.x (Python 3.6 or higher recommended)

## Installation

No additional packages are required. The calculator uses only Python's built-in functions.

## Usage

1. Run the calculator script:
   ```bash
   python calculator.py
   ```

2. Follow the prompts:
   - Enter the first number
   - Enter the second number
   - Select an operation (+, -, *, /)

3. View the result displayed on the screen

## Example Usage

```
Simple Calculator
Operations:
1. Addition (+)
2. Subtraction (-)
3. Multiplication (*)
4. Division (/)
Enter first number: 10
Enter second number: 5
Enter operation (+, -, *, /): +
Result: 15.0
```

## Error Handling

The calculator includes error handling for:

- **Division by Zero**: If you attempt to divide by zero, you'll receive an error message: "Error: Cannot divide by zero!"
- **Invalid Input**: If non-numeric values are entered, you'll receive: "Invalid input! Please enter numbers only."
- **Invalid Operation**: If an unsupported operation is selected, you'll receive: "Invalid operation selected!"

## Code Structure

- `calculator()`: Main function that handles user input, performs calculations, and displays results
- Uses `try-except` block to handle `ValueError` exceptions
- Conditional statements to perform operations based on user selection

## License

This project is open source and available for educational purposes.

