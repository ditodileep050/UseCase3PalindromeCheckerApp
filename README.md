# UseCase3 – Palindrome Check Using String Reverse

## 🧠 Objective
This use case demonstrates how to check whether a string is a palindrome by reversing it using a loop and comparing it with the original string.

A palindrome is a word that reads the same forward and backward.

Example:
racecar → Palindrome  
hello → Not a Palindrome  

---

## 🎯 Goal
Check whether a string is a palindrome by reversing it.

---

## 🔄 Flow

1. Program starts
2. Original string is stored in a variable
3. String is reversed using a loop
4. Original string is compared with reversed string
5. Result is displayed
6. Program exits

---

## 📚 Key Concepts Used

- **Loop (for loop)** – Used to iterate from the last character to the first.
- **String Immutability** – Strings in Java cannot be modified; each concatenation creates a new String object.
- **String Concatenation (+)** – Used to build the reversed string character by character.
- **equals() Method** – Used to compare actual content of two strings.
- **Console Output** – `System.out.println()` is used to display results.

---

## 🛠 Data Structure Used
String

---

## ⚙️ How to Run

1. Compile the program:
   ```bash
   javac UseCase3PalindromeCheckerApp.java
   ```

2. Run the program:
   ```bash
   java UseCase3PalindromeCheckerApp
   ```

---

## 📌 Example

### Hardcoded Input
```
racecar
```

### Output
```
racecar is a Palindrome
```

---

## 🚀 Learning Outcome

This use case helps in understanding:

- How to reverse a string manually using a loop
- String immutability in Java
- Importance of equals() for string comparison
- Basic transformation-based validation logic

---

## 👨‍💻 Author

Dito Dileep  
B.Tech Computer Science (AI & ML)  
SRM Institute of Science and Technology
