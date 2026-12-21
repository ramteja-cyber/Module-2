## S Ramteja Pitani (Module-2)


---

# 1. Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## Program

```python
# Built-in Functions - Binary Conversion in Python

a = 16
binary_value = bin(a)
print("Binary representation of", a, "is:", binary_value)
```

## Output

```text
Binary representation of 16 is: 0b10000
```

## Result

Thus, the Python program to convert the number 16 into its binary representation using the built-in `bin()` function was executed successfully and the output was verified.

---

# 2. Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## Program

```python
# Functions in Python: Modulo Calculator

def result(a, b):
    print("Modulo (a % b):", a % b)

num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

result(num1, num2)
```

## Output

```text
Enter first number: 17
Enter second number: 5
Modulo (a % b): 2
```

## Result

Thus, the Python program defining a function to calculate the modulo of two numbers was executed successfully and the output was verified.

---

# 3. Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## Program

```python
# Lambda Function in Python: Addition of Two Numbers

num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

f = lambda a, b: a + b

print("Sum:", f(num1, num2))
```

## Output

```text
Enter first number: 15
Enter second number: 25
Sum: 40
```

## Result

Thus, the Python program using a lambda function to add two numbers was executed successfully and the output was verified.

---

# 4. 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## Program

```python
# Looping(Patterns) - Pascal's Triangle Generator in Python

import math

rows = int(input("Enter the number of rows: "))

for n in range(rows):
    print(" " * (rows - n - 1), end="")
    for k in range(n + 1):
        value = math.factorial(n) // (math.factorial(k) * math.factorial(n - k))
        print(value, end=" ")
    print()
```

## Output

```text
Enter the number of rows: 5
    1 
   1 1 
  1 2 1 
 1 3 3 1 
1 4 6 4 1
```

## Result

Thus, the Python program to generate Pascal's Triangle for a given number of rows was executed successfully and the output was verified.

---

# 5. Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## Program

```python
# Loops in Python: Palindrome Number Checker

num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print(num, "is a Palindrome number.")
else:
    print(num, "is not a Palindrome number.")
```

## Output

```text
Enter a number: 121
121 is a Palindrome number.
```

## Result

Thus, the Python program to check whether a given number is a palindrome using a `while` loop was executed successfully and the output was verified.
