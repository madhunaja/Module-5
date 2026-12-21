# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program

```python
class Student:
    def __init__(self, name):
        self.a = name

    def show(self):
        print("This is non-parameterized constructor")
        print(f"Welcome, {self.a}!")

student_name = input("Enter student name: ")
student = Student(student_name)
student.show()

```

## Output

```text
Enter student name: Aarav
This is non-parameterized constructor
Welcome, Aarav!

```

## Result

A `Student` class was created with an `__init__` constructor storing the student's name in `self.a`, and the `show()` method successfully displayed the constructor message along with the welcome message.
