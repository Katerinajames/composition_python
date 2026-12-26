# Date and Employee Classes

A simple Python project that implements a `Date` class with basic validation (including leap years) and an `Employee` class that uses the `Date` class for birth and hire dates.

## Features

- **Date class**:
  - Validates month (1–12)
  - Validates year (≥ 0)
  - Validates day according to the month
  - Correctly handles leap years (February 29)
  - Displays the date in `DD/MM/YYYY` format
  **Employee class**:
  - Stores first name and last name
  - Creates and stores birth date and hire date using the `Date` class

## Requirements

- Python 3.6 or higher

## How to Use

### Create a Date object

```python
date = Date(2, 29, 2024)   # 29/02/2024 (leap year)
date = Date(12, 25, 2023)  # 25/12/2023

Create an Employee object
python

emp = Employee(
    firstName="John",
    lastName="Doe",
    birthMonth=5,
    birthDay=15,
    birthYear=1990,
    hireMonth=3,
    hireDay=10,
    hireYear=2020
)Example
python

from your_file_name import Date, Employee

# Create an employee
employee = Employee("Maria", "Papadopoulou", 2, 29, 2000, 9, 1, 2022)

print(f"Name: {employee.firstName} {employee.lastName}")

Error Handling

The Date class raises a ValueError if:

    Month is not between 1 and 12
    Year is negative
    Day is invalid for the given month (including non-leap year February 29)

Author

Katherine
