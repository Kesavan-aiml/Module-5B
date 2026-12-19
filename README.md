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
~~~

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

elements = []
print("Enter the elements row-wise:")

for _ in range(rows):
    row = list(map(int, input().split()))
    elements.append(row)

array = np.array(elements)
sorted_array = np.sort(array, axis=0)

print("Original Array:")
print(array)
print("Column-wise Sorted Array:")
print(sorted_array)

~~~

## Output

<img width="786" height="687" alt="image" src="https://github.com/user-attachments/assets/1a7f02c4-006a-4fa7-b80e-23815310bf09" />


## Result

Thus the program that sorts the elements in each column of a given 2D array in ascending order has been executed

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
~~~

import numpy as np

x = np.array([5, 3, 8, 6, 1])
y = np.array([2, 3, 7, 9, 1])

indices = np.where(x >= y)

print("Array x:", x)
print("Array y:", y)
print("Indices where x >= y:", indices[0])

~~~

## Output

<img width="636" height="290" alt="image" src="https://github.com/user-attachments/assets/7bb50f6d-ff5c-480d-ad3a-0f8aeb69932b" />


## Result

Thus the program using NumPy that finds the indices where elements in array x are greater than or equal to their corresponding elements in array yhas been executed

# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
~~~
import numpy as np

# Original 2D array
arr = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])

# New column to insert
new_col = np.array([10, 11, 12])

# Delete the second column (index 1)
arr_modified = np.delete(arr, 1, axis=1)

# Insert the new column at index 1
arr_updated = np.insert(arr_modified, 1, new_col, axis=1)

print("Original Array:")
print(arr)

print("\nUpdated Array:")
print(arr_updated)

~~~

## Output

<img width="511" height="473" alt="image" src="https://github.com/user-attachments/assets/3c74b8d6-db98-4b66-b581-5c362e04b03e" />


## Result

Thus the program that deletes the second column from a given 2D array and inserts a new column at the same position has been executed

# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
~~~
import pandas as pd
import numpy as np

exam_data = {
    'name': ['Anmol', 'Riya', 'Krish', 'Sneha', 'Ayaan'],
    'score': [12.5, 9.0, 16.5, np.nan, 9.5],
    'attempts': [1, 3, 2, 3, 2],
    'qualify': ['yes', 'no', 'yes', 'no', 'yes']
}

labels = ['a', 'b', 'c', 'd', 'e']

df = pd.DataFrame(exam_data, index=labels)
print(df)

~~~

## Output

<img width="587" height="400" alt="image" src="https://github.com/user-attachments/assets/54d74e03-7d4c-4db1-93e5-36d284348ba5" />


## Result

Thus the program to Create and Display a DataFrame with Custom Index Labels has been executed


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
~~~
import pandas as pd

student_data1 = {
    'Name': ['Anu', 'Ravi', 'Kiran'],
    'Score': [85, 92, 78]
}

student_data2 = {
    'Name': ['Meena', 'Karthik'],
    'Score': [88, 90]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

result = pd.concat([df1, df2], axis=0)
print(result)

~~~

## Output

<img width="545" height="375" alt="image" src="https://github.com/user-attachments/assets/76b6a34a-ad6a-4bc5-b5ea-192d7839d644" />


## Result

Thus the program using Pandas to join two DataFrames along rows (row-wise concatenation) and assign all data to a new DataFrame has been executed
