# grading-sysytem
# Student Grading System

This is a simple Python program to calculate grades and pass/fail status
based on marks entered by the user.

## Features

-   Accepts user input for marks
-   Determines grade (A, B, C, D)
-   Checks whether the student has passed or failed

## Code

``` python
a = int(input("Enter the marks: "))

if a > 90:
    grade = "A"
elif a > 80:
    grade = "B"
elif a >= 33:
    grade = "C"
else:
    grade = "D"

print(f"person is in {grade} grade")

if a >= 33:
    print("person is pass")
else:
    print("person is fail")
```

## Example Output

    Enter the marks: 85
    person is in B grade
    person is pass
