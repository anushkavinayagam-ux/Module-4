## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

```
dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'d': 4, 'e': 5, 'a': 10}

def merge():
    result = {**dict1, **dict2}
    print("Merged dictionary:", result)

merge()
```

## Output
<img width="867" height="251" alt="image" src="https://github.com/user-attachments/assets/836ac89c-3d6a-4f39-b7cc-1cbb1ba810f5" />

## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator was successfully executed, and the output was verified.
