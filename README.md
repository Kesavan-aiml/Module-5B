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
