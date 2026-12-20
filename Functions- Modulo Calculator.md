# Functions in Python: Modulo Calculator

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

![Question-2 Output](screenshots/Question-2-output.png)

```text
Enter first number: 17
Enter second number: 5
Modulo (a % b): 2
```

## Result

Thus, the Python program defining a function to calculate the modulo of two numbers was executed successfully and the output was verified.
