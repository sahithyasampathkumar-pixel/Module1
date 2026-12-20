
# Ex 1:Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 💻 Program
```
a = True
b = False

print("Boolean Operations:")
print("a and b =", a and b)
print("a or b =", a or b)
print("not a =", not a)
print("not b =", not b)

print("Arithmetic Operations:")
print("a + b =", a + b)
print("a - b =", a - b)
print("a * b =", a * b)
print("a / (a + a) =", a / (a + a))
```
## Output
```
Boolean Operations:
a and b = False
a or b = True
not a = False
not b = True

Arithmetic Operations:
a + b = 1
a - b = 1
a * b = 0
a / (a + a) = 0.5
```
## Result
Thus, the Python program to evaluate and print Boolean and arithmetic expressions involving True and False was executed successfully.
