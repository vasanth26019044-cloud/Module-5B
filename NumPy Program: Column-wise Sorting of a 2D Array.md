# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
Add code here

import numpy as np

a = np.array([[7, 2, 9],
              [4, 8, 1],
              [5, 3, 6]])

b = np.sort(a, axis=0)

print("Original array:")
print(a)
print("Column-wise sorted array:")
print(b)

## Output

<img width="1405" height="447" alt="image" src="https://github.com/user-attachments/assets/2a1f6a5e-eeed-4f9d-8445-8fbce853e594" />


## Result

Thus, the NumPy program to sort the elements in each column of a given 2D array in ascending order using np.sort() with axis=0 was written and executed successfully, and the output was verified.
