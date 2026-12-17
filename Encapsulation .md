# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program

```
class Rectangle:
    def __init__(self, length=6, breadth=4):
        # double underscore makes these private inside the class
        self.__length = length
        self.__breadth = breadth
        self.display()

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


rect = Rectangle()
```
## Output

<img width="190" height="92" alt="image" src="https://github.com/user-attachments/assets/b97f2a2a-5782-4307-abe2-9462bbd4cdc5" />


## Result
Thus, a Python program implementing encapsulation in a Rectangle class using private member variables __length and __breadth was written, executed, and verified successfully.
