# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program

```
from abc import ABC, abstractmethod


class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass


class Rectangle(Shape):
    def __init__(self, length=5, breadth=3):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        # l * b
        return self.length * self.breadth


class Circle(Shape):
    def __init__(self, radius=4):
        self.radius = radius

    def calculate_area(self):
        # using 3.14 for pi here
        return 3.14 * self.radius * self.radius


rect = Rectangle()
circ = Circle()

print("Rectangle Area:", rect.calculate_area())
print("Circle Area:", circ.calculate_area())
```

## Output

<img width="267" height="97" alt="image" src="https://github.com/user-attachments/assets/5c64725c-77e5-4381-ad50-02d766b7e551" />


## Result
Thus, a Python program defining an abstract class Shape with an abstract method calculate_area and implementing it in Rectangle and Circle subclasses was written, executed, and verified successfully.
