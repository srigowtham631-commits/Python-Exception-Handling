# Python Exception Handling Project

## Project Overview
This project demonstrates exception handling in Python. It asks the user for a file name and a number, reads the file, and performs division while handling common errors without crashing.

## Technologies Used
- Python 3
- VS Code

## Concepts Covered
1. try, except, else and finally.
2. Catching specific exceptions.
3. FileNotFoundError.
4. ValueError.
5. ZeroDivisionError.
6. Raising custom exceptions.

## Project Files
- `main.py` – Main Python program.
- `sample.txt` – Sample input file.

## How to Run
1. Install Python 3.
2. Download or clone this repository.
3. Open the folder in VS Code.
4. Open the terminal.
5. Run:

```bash
python main.py
```

## Sample Test Cases

### Test 1: Missing File
Input: `unknown.txt`

Expected message: File not found.

### Test 2: Invalid Number
Input: `hello`

Expected message: Please enter a valid number.

### Test 3: Division by Zero
Input: `0`

Expected message: Cannot divide by zero.

### Test 4: Unusual Case
Input: Empty file.

Expected message: File is empty.

## What I Learned
- Handling runtime errors.
- Using try and except blocks.
- Catching specific exceptions.
- Raising custom exceptions.
- Writing programs that handle unexpected inputs.

## Conclusion
This project improved my understanding of Python exception handling and error management through practical examples.
