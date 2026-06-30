# Java Calculator

## Overview

This is a simple command-line calculator application written in Java. The program allows users to perform basic arithmetic operations by entering two numbers and selecting an operation from a menu.

## Features

* Addition
* Subtraction
* Multiplication
* Division
* Division-by-zero error handling
* Invalid menu selection handling

## Technologies Used

* Java
* `Scanner` class for user input

## How It Works

1. The program prompts the user to enter the first number.
2. The user enters the second number.
3. A menu of available operations is displayed:

   * 1 - Addition
   * 2 - Subtraction
   * 3 - Multiplication
   * 4 - Division
4. The user selects an operation by entering the corresponding number.
5. The program calculates and displays the result.
6. If division by zero is attempted, the program displays an error message.
7. If an invalid menu option is selected, the program informs the user.

## Example

```text
Enter the first number:
10

Enter the second number:
5

Choose an Operation:
1. Addition
2. Subtraction
3. Multiplication
4. Division

3

Result: 50.0
```

## Project Structure

```text
day3/
└── Calculator.java
```

## How to Run

1. Compile the program:

```bash
javac day3/Calculator.java
```

2. Run the program:

```bash
java day3.Calculator
```

## Future Improvements

* Replace the `if-else` statements with a `switch` statement.
* Allow the user to perform multiple calculations without restarting the program.
* Add support for additional operations such as modulus, exponentiation, and square root.
* Improve input validation to handle non-numeric entries.
* Close the `Scanner` object before the program exits.

## Author

Created as a beginner Java project to practice user input, conditional statements, and arithmetic operations.
