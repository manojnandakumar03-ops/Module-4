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
```
# Define a dictionary
my_dict = {'c': 'orange', 'a': 'banana', 'b': 'apple'}

# Sort dictionary by keys
sort_keys = dict(sorted(my_dict.items()))

# Sort dictionary by values
sort_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

# Display the dictionaries
print("Original Dictionary:", my_dict)
print("Dictionary sorted by keys:", sort_keys)
print("Dictionary sorted by values:", sort_values)
```

## Sample Output
```
Original Dictionary: {'c': 'orange', 'a': 'banana', 'b': 'apple'}
Dictionary sorted by keys: {'a': 'banana', 'b': 'apple', 'c': 'orange'}
Dictionary sorted by values: {'b': 'apple', 'a': 'banana', 'c': 'orange'}
```

## Result
Thus, the Python program successfully sorts a dictionary in alphabetical order based on both keys and values.

