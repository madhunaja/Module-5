# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program

```python
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print(f"Employee ID: {self.employee_id}")
        print(f"Name: {self.getName()}")
        print(f"Age: {self.getAge()}")
        print(f"Department: {self.department}")


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print(f"Patient ID: {self.patient_id}")
        print(f"Name: {self.getName()}")
        print(f"Age: {self.getAge()}")
        print(f"Disease: {self.disease}")


print("Enter Employee Details:")
e_name = input("Enter name: ")
e_age = int(input("Enter age: "))
e_id = input("Enter employee ID: ")
e_dept = input("Enter department: ")

print("\nEnter Patient Details:")
p_name = input("Enter name: ")
p_age = int(input("Enter age: "))
p_id = input("Enter patient ID: ")
p_disease = input("Enter disease: ")

emp = Employee(e_name, e_age, e_id, e_dept)
pat = Patient(p_name, p_age, p_id, p_disease)

print("\nEmployee Details:")
emp.getEmployeeDetails()

print("\nPatient Details:")
pat.getPatientDetails()

```

## Output

```text
Enter Employee Details:
Enter name: Priya
Enter age: 29
Enter employee ID: E101
Enter department: HR

Enter Patient Details:
Enter name: Rahul
Enter age: 34
Enter patient ID: P205
Enter disease: Fever

Employee Details:
Employee ID: E101
Name: Priya
Age: 29
Department: HR

Patient Details:
Patient ID: P205
Name: Rahul
Age: 34
Disease: Fever

```

## Result

A Python program demonstrating **Hierarchical Inheritance** was successfully implemented using a base class `Details` and two derived classes `Employee` and `Patient`, collecting and displaying their respective details using class methods.


