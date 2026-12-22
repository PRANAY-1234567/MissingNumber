# 🔍 Find the Missing Number in a List Using Python

## 📌 Project Overview

This Python program finds a missing number from a sequence of consecutive natural numbers.

The program assumes that the sequence starts from **1 and ends at n**, with exactly one number missing from the list.

It uses a mathematical formula to calculate the expected sum of the complete sequence and compares it with the actual sum of the given list.

The difference between these two sums gives the missing number.

## 🚀 Features

- Finds a missing number from a sequence.
- Uses a mathematical formula instead of checking every number.
- Uses Python's built-in `sum()` function.
- Demonstrates list handling and arithmetic operations.
- Includes an alternative solution using a loop.
- Beginner-friendly implementation.

## 🛠️ Technologies Used

- **Python 3**
- Lists
- Arithmetic Operations
- Built-in Functions
- Conditional and Loop Concepts

## 💻 Source Code

```python
arr = [1, 2, 3, 5]
n = 5

# Calculate the expected sum
total = n * (n + 1) // 2

# Calculate the actual sum
sum_arr = sum(arr)

# Find the missing number
missing = total - sum_arr

print("Missing number is:", missing)
```

## 🧠 How It Works

### 1. Understand the Problem

Given list:

```python
arr = [1, 2, 3, 5]
n = 5
```

Expected sequence:

```text
1, 2, 3, 4, 5
```

The number `4` is missing from the sequence.

### 2. Calculate the Expected Sum

```python
total = n * (n + 1) // 2
```

The mathematical formula for calculating the sum of the first n natural numbers is:

\[
S = \frac{n(n+1)}{2}
\]

Example:

```text
n = 5

Total = 5 × (5 + 1) / 2
      = 5 × 6 / 2
      = 15
```

### 3. Calculate the Actual Sum

```python
sum_arr = sum(arr)
```

The `sum()` function adds all the elements in the given list.

```text
1 + 2 + 3 + 5 = 11
```

### 4. Find the Missing Number

```python
missing = total - sum_arr
```

Subtract the actual sum from the expected sum.

```text
Missing Number = 15 - 11
               = 4
```

### 5. Display the Result

```python
print("Missing number is:", missing)
```

## ▶️ Output

```text
Missing number is: 4
```

## 📸 Program Output

![Python Missing Number Program Output](https://github.com/user-attachments/assets/17686aea-08a0-47fb-b0a4-5a5cc0210cff)

## 🔑 Key Concepts Demonstrated

- Python list creation and handling.
- Mathematical formulas.
- Built-in `sum()` function.
- Arithmetic operations.
- Integer division (`//`).
- Basic problem-solving techniques.
- Time complexity analysis.

## ⏱️ Time and Space Complexity

**Time Complexity: O(n)**

- Calculating the expected sum takes O(1) time.
- Calculating the actual list sum takes O(n) time.
- Finding the difference takes O(1) time.

**Space Complexity: O(1)** auxiliary space, excluding the input list.

## 🔄 Alternative Approach: Using a Loop

Another way to find the missing number is to iterate through the expected sequence and check whether each number exists in the list.

```python
arr = [1, 2, 3, 5]
n = 5

missing = 0

for i in range(1, n + 1):
    if i not in arr:
        missing = i
        break

print("Missing number is:", missing)
```

**Output:**

```text
Missing number is: 4
```

**Complexity Comparison:**

| Approach | Time Complexity |
|---|---|
| Mathematical Formula | O(n) |
| Loop with List Membership | O(n²) |

The mathematical approach is more efficient for larger lists because it avoids repeated list membership checks.

## ⚠️ Important Assumptions

This solution works correctly when:

- The sequence starts from 1.
- The sequence ends at n.
- Exactly one number is missing.
- All other numbers are present.
- There are no duplicate values.
- The list contains valid integers.

## 📚 Learning Outcomes

After completing this program, you will understand:

- How to solve list-based problems using mathematical formulas.
- How to calculate the sum of natural numbers.
- How to use Python's built-in functions.
- How to find missing values using arithmetic operations.
- How to compare mathematical and loop-based approaches.
- How to analyse the time complexity of a program.

## 👨‍💻 Author

**Pranay Jadhao**

Python Programming | Data Analysis | Problem Solving
