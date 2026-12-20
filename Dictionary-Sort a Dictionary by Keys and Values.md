# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**
---

## 🧪Program
Add Code here
```
my_dict = {
    'banana': 'yellow',
    'apple': 'red',
    'grapes': 'green',
    'orange': 'orange'
}

# Sort dictionary by keys
sorted_keys = dict(sorted(my_dict.items()))

# Sort dictionary by values
sorted_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

print("Original Dictionary:", my_dict)
print("Dictionary sorted by keys:", sorted_keys)
print("Dictionary sorted by values:", sorted_values)
```

## Sample Output
<img width="1297" height="187" alt="image" src="https://github.com/user-attachments/assets/aca003c6-9988-4201-88ba-55462cf75937" />

## Result
Thus, the Python program to sort a dictionary by keys and values in alphabetical order was successfully executed, and the output was verified.
