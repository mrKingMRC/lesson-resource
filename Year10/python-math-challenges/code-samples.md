# Python Maths Challenge - Examples & Support

Use this guide if you get stuck. These examples show common Python skills that may help with the challenge.

---

# What goes in maths_challenge.py?

This file contains the Python code that the computer runs.

Example:

```python
print("Welcome to the Maths Challenge")
```

---

# What goes in README.md?

The README explains your project to another person.

Example:

```markdown
# Python Maths Challenge

This program asks the user maths questions and keeps score.

## How to Run

1. Open a terminal.
2. Run:

```bash
python maths_challenge.py
```
```

The README is for people.

The Python file is for the computer.

---

# Example 1: print()

Use `print()` to display information.

```python
print("Hello")
print("Welcome to the challenge")
```

Output:

```text
Hello
Welcome to the challenge
```

---

# Example 2: input()

Use `input()` to get information from the user.

```python
name = input("What is your name? ")
```

If the user types:

```text
Steve
```

Then the variable `name` stores:

```text
Steve
```

---

# Example 3: Variables

Variables store information.

```python
name = "Steve"
score = 3
```

---

# Example 4: f-Strings

Use f-strings to include variables in text.

```python
name = "Steve"

print(f"Welcome {name}")
```

Output:

```text
Welcome Steve
```

Another example:

```python
score = 4

print(f"You scored {score} points")
```

Output:

```text
You scored 4 points
```

---

# Example 5: Lists

Lists store multiple values.

```python
questions = [
    "What is 2 + 2?",
    "What is 5 + 5?",
    "What is 10 - 3?"
]
```

Access an item in a list:

```python
print(questions[0])
```

Output:

```text
What is 2 + 2?
```

---

# Example 6: Question and Answer Pairs

A useful list structure for this challenge:

```python
questions = [
    ("What is 2 + 2?", 4),
    ("What is 5 * 4?", 20),
    ("What is 10 - 7?", 3)
]
```

Each item contains:

```python
(question, answer)
```

---

# Example 7: Functions

Functions let you reuse code.

```python
def say_hello():
    print("Hello")
```

Run the function:

```python
say_hello()
```

Output:

```text
Hello
```

---

# Example 8: Functions with Parameters

Parameters allow information to be passed into a function.

```python
def greet(name):
    print(f"Hello {name}")
```

Run the function:

```python
greet("Steve")
```

Output:

```text
Hello Steve
```

---

# Example 9: Returning a Value

Functions can return information.

```python
def is_even(number):
    return number % 2 == 0
```

Example:

```python
result = is_even(4)

print(result)
```

Output:

```text
True
```

---

# Example 10: A Question Function

A function suitable for this challenge might look like this:

```python
def ask_question(question, correct_answer):

    user_answer = int(input(question + " "))

    if user_answer == correct_answer:
        print("Correct")
        return True

    print("Incorrect")
    return False
```

Example:

```python
ask_question("What is 2 + 2?", 4)
```

---

# Example 11: for Loops

A loop repeats code.

```python
for number in [1, 2, 3]:
    print(number)
```

Output:

```text
1
2
3
```

---

# Example 12: Looping Through Questions

```python
questions = [
    ("What is 2 + 2?", 4),
    ("What is 3 + 4?", 7)
]

for question, answer in questions:
    print(question)
```

---

# Example 13: Keeping Score

Start with a score of zero.

```python
score = 0
```

Increase the score:

```python
score += 1
```

Example:

```python
if ask_question(question, answer):
    score += 1
```

---

# Example 14: if Statements

Use `if` statements to make decisions.

```python
if answer == 4:
    print("Correct")
else:
    print("Incorrect")
```

---

# Example 15: Converting Input to Numbers

`input()` always returns text.

```python
answer = input("Answer: ")
```

To compare answers as numbers:

```python
answer = int(input("Answer: "))
```

---

# Common Errors

## Error 1: Missing Quotation Marks

Wrong:

```python
print(Hello)
```

Correct:

```python
print("Hello")
```

---

## Error 2: Missing Brackets

Wrong:

```python
print "Hello"
```

Correct:

```python
print("Hello")
```

---

## Error 3: Using = Instead of ==

Wrong:

```python
if answer = 4:
```

Correct:

```python
if answer == 4:
```

---

## Error 4: Indentation Errors

Wrong:

```python
if answer == 4:
print("Correct")
```

Correct:

```python
if answer == 4:
    print("Correct")
```

---

## Error 5: Comparing Text to a Number

Wrong:

```python
answer = input("Answer: ")

if answer == 4:
```

Correct:

```python
answer = int(input("Answer: "))

if answer == 4:
```

---

# Example Commit Messages

Avoid commit messages like:

```text
stuff
```

Instead use meaningful messages:

```text
Add maths challenge program
```

```text
Add question function and scoring
```

```text
Update README with instructions
```

```text
Fix scoring bug
```

```text
Add extra maths questions
```

---

# GitHub Workflow Summary

## Step 1

Create a repository.

## Step 2

Open a Codespace.

## Step 3

Create:

```text
maths_challenge.py
```

## Step 4

Write and test your Python program.

## Step 5

Update:

```text
README.md
```

## Step 6

Open **Source Control**.

## Step 7

Stage your changes.

## Step 8

Write a commit message.

## Step 9

Click **Commit**.

## Step 10

Click **Sync Changes**.

## Step 11

Refresh GitHub and check your files are visible.

---

# Minimum Success Criteria

Your solution should contain all of these parts:

```python
print(...)

name = input(...)

questions = [...]

def ask_question(...):
    ...

score = 0

for ... in ...:
    ...

print(f"...")
```

If your program:

- asks for input
- uses `print()`
- uses a list
- uses a function
- uses a loop
- uses an f-string
- keeps score

then you are on the right track.

---

# Optional Extension Ideas

## Random Questions

```python
import random

number1 = random.randint(1, 10)
number2 = random.randint(1, 10)
```

---

## Difficulty Levels

```python
difficulty = input("Easy, Medium or Hard? ")
```

---

## Store User Answers

```python
answers = []

answers.append(user_answer)
```

---

## Show All Answers at the End

```python
for answer in answers:
    print(answer)
```

---

# Challenge Tip

When you get an error:

1. Read the error message carefully.
2. Look for the line number mentioned.
3. Check spelling, brackets and indentation.
4. Search online if you are unsure.
5. Ask a classmate or your teacher for help if needed.

Finding and fixing errors is a normal part of programming.