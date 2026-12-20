# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program

Add code here

import pandas as pd

student_data1 = pd.DataFrame({
    'student_id': ['S1', 'S2', 'S3'],
    'name': ['Danniella', 'Ayesha', 'Ravi'],
    'marks': [200, 210, 190]
})

student_data2 = pd.DataFrame({
    'student_id': ['S4', 'S5', 'S6'],
    'name': ['Priya', 'Kiran', 'Meena'],
    'marks': [205, 195, 220]
})

result = pd.concat([student_data1, student_data2], axis=0)

print(result)

## Output

<img width="1441" height="578" alt="image" src="https://github.com/user-attachments/assets/b3daca02-0005-40e1-85c3-f6887b764025" />


## Result

Thus, the Python program to join two DataFrames along rows using pd.concat() with axis=0 and assign all data to a new DataFrame was written and executed successfully, and the output was verified.
