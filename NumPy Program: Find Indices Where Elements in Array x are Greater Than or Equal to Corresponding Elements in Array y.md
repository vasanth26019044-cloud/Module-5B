# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program

Add code here


import numpy as np

x = np.array([5, 2, 8, 4, 7])
y = np.array([3, 6, 8, 1, 9])

indices = np.where(x >= y)

print(indices)

## Output

<img width="1392" height="347" alt="image" src="https://github.com/user-attachments/assets/3d513b27-964c-4dc0-bee7-e75e1628ec5b" />


## Result

Thus, the NumPy program to find the indices where elements in array x are greater than or equal to the corresponding elements in array y using np.where() was written and executed successfully, and the output was verified.
