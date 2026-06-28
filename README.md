# Password_complexity_checker
I created a python code to check whether the give password is easy to indentify by third party
Here's a more detailed and professional **README.md** description for **Task-03: Password Complexity Checker**.

---

# 🔐 Password Complexity Checker

## 📖 Description

The **Password Complexity Checker** is a Python-based security tool designed to evaluate the strength of user passwords by analyzing multiple security parameters. Weak passwords are one of the leading causes of unauthorized access and cyberattacks. This project helps users understand the importance of creating strong passwords by providing instant feedback and recommendations.

The application checks whether a password satisfies industry-standard security requirements, including minimum length, uppercase letters, lowercase letters, numeric digits, and special characters. Based on these criteria, the password is assigned a security rating such as **Weak**, **Moderate**, **Strong**, or **Very Strong**.

In addition to displaying the password strength, the tool provides personalized suggestions to improve weak passwords, making it useful for students, beginners in cybersecurity, and anyone interested in improving password security.

---

## 🎯 Objectives

* Evaluate password strength using multiple security rules.
* Help users create stronger and more secure passwords.
* Demonstrate basic cybersecurity concepts through Python programming.
* Improve awareness of password security best practices.

---

## ✨ Features

* ✔️ Checks minimum password length.
* ✔️ Detects uppercase letters (A–Z).
* ✔️ Detects lowercase letters (a–z).
* ✔️ Checks for numeric digits (0–9).
* ✔️ Identifies special characters (!, @, #, $, %, etc.).
* ✔️ Calculates password strength.
* ✔️ Displays password rating (Weak, Moderate, Strong, Very Strong).
* ✔️ Provides suggestions for improving weak passwords.
* ✔️ Simple command-line interface.
* ✔️ Lightweight and easy to use.

---

## ⚙️ Password Evaluation Criteria

The tool evaluates passwords using the following conditions:

* Minimum length of **8 characters**
* Contains at least **one uppercase letter**
* Contains at least **one lowercase letter**
* Contains at least **one digit**
* Contains at least **one special character**

The more conditions satisfied, the stronger the password rating.

---

## 🛠️ Technologies Used

* **Python 3**
* **Regular Expressions (`re` module)**
* Standard Python libraries

---

## 🚀 How It Works

1. The user enters a password.
2. The program analyzes the password against predefined security rules.
3. Each satisfied condition contributes to the overall score.
4. The final strength level is calculated.
5. Feedback and improvement suggestions are displayed.

---

## 📌 Sample Output

```
Enter Password: Password@123

Password Length      : ✔
Uppercase Letter     : ✔
Lowercase Letter     : ✔
Number               : ✔
Special Character    : ✔

Password Strength: Very Strong

Excellent! Your password meets all recommended security requirements.
```

### Example of Weak Password

```
Enter Password: abc123

Password Strength: Weak

Suggestions:
- Increase password length to at least 8 characters.
- Add uppercase letters.
- Include special characters.
```

---

## 💡 Applications

* User account registration systems
* Login authentication systems
* Cybersecurity awareness training
* Educational Python projects
* Password validation tools

---

## 🔒 Security Note

This project **does not store, transmit, or share passwords**. Passwords are analyzed only during program execution, making it suitable for learning password security concepts in a safe and ethical manner.

---

## 📚 Learning Outcomes

By completing this project, you will learn:

* Password security principles
* Input validation techniques
* Regular expressions in Python
* Conditional statements and decision-making
* String manipulation
* Basic cybersecurity best practices

---


