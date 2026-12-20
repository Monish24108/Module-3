# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="660" height="290" alt="image" src="https://github.com/user-attachments/assets/373e4f43-b7a3-462f-bbd0-c7e273e85777" />

## Output
<img width="208" height="44" alt="image" src="https://github.com/user-attachments/assets/1c2bfb0d-969b-47a6-8d91-b397535e0de2" />


## Result
