# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
Add code here
```
try:
    count = 0

    file = open("story.txt", "r")

    for line in file:
        if not line.startswith('T'):
            count += 1

    file.close()

    print("Number of lines not starting with T:", count)

except FileNotFoundError:
    print("File not found!")
```

## Output
<img width="1182" height="161" alt="image" src="https://github.com/user-attachments/assets/9db7d349-3d0a-41cf-b760-e766488c92a2" />

## Result
Thus, the Python program to count the lines that do not start with 'T' was successfully implemented using the try-except block to handle the FileNotFoundError.
