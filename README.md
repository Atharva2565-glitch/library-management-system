# 📚 Library Management System

A **Java Console-Based Library Management System** developed using **Object-Oriented Programming (OOP)** concepts. This project allows users to manage library books efficiently through a simple menu-driven interface. It supports adding, searching, issuing, returning, and storing book records permanently using file handling.

---

# 📖 Project Description

The Library Management System is a console application built in Java to simplify library operations. Instead of maintaining records manually, this application stores all book information digitally in a text file.

The project demonstrates the use of Java programming concepts such as classes, objects, collections, file handling, exception handling, loops, and conditional statements.

![Library Management System — portfolio card](docs/card-screenshot.png)

---

# ✨ Features

* 📚 Add New Books
* 📖 Display All Books
* 🔍 Search Book by ID
* 🔍 Search Book by Name
* 👤 Search Book by Author
* 🌐 Search Book by Language
* 📤 Issue a Book
* 📥 Return a Book
* 💸 Late Fine Calculated From the Stored Issue Date (₹10/day after 7 days)
* 💾 Automatic Data Saving
* 📂 Load Existing Books from File at Startup
* 🗑 Remove Books
* 🆔 Duplicate Book ID Check
* 🔐 Login (demo credentials: `admin` / `1234`)
* ❌ Input Validation
* 🖥 Simple Console Menu

---

# 🛠 Technologies Used

* Java
* Object-Oriented Programming (OOP)
* ArrayList
* File Handling
* Scanner Class
* VS Code
* Git
* GitHub

---

# 📂 Project Structure

```text
library-management-system/
│
├── Main.java          # Main program and menu
├── Book.java          # Book class
├── books.txt          # Stores all book records
├── README.md          # Project documentation
└── .gitignore         # Ignore compiled files
```

---

# ⚙️ Requirements

* Java JDK 17 or above
* VS Code (or IntelliJ/Eclipse)
* Git (optional)
* Windows/Linux/macOS

---

# ▶️ Installation

### Step 1

Clone the repository.

```bash
git clone https://github.com/Atharva2565-glitch/library-management-system.git
```

---

### Step 2

Open the project in VS Code.

---

### Step 3

Open the terminal.

---

### Step 4

Compile the program.

```bash
javac Main.java
```

---

### Step 5

Run the program.

```bash
java Main
```

---

# 🔐 Login

Demo credentials — username: `admin`, password: `1234`. Wrong credentials exit the program. Run the app from the project folder so it finds `books.txt` (created automatically with 31 sample books on first run).

# 📋 Sample Menu

```text
========== LIBRARY MANAGEMENT SYSTEM ==========
1. Add Book
2. Display Books
3. Search Book By Name
4. Search Book By ID
5. Issue Book
6. Return Book
7. Search By Author
8. Search Book By Language
9. Remove Book
10. Exit
===============================================
```

---

# 📂 Data Storage

The project uses **books.txt** to store all book records.

Each record contains:

* Book ID
* Book Name
* Author Name
* Language
* Issue Status
* Issued To (student name, when issued)
* Issue Date (when issued — used to calculate the late fine on return)

Data is automatically loaded whenever the program starts and saved whenever changes are made.

---

# 🧠 Concepts Used

* Classes and Objects
* Constructors
* Encapsulation
* ArrayList Collection
* Static Members
* Methods
* Loops
* Conditional Statements
* File Handling
* Exception Handling
* Scanner Class

---

# 🚀 Future Improvements

* Graphical User Interface (GUI)
* Login Authentication
* Database Integration (MySQL)
* Book Categories
* Student Management
* Admin Panel
* Barcode Support
* Email Notifications

---

# 🎯 Learning Outcomes

This project helped in understanding:

* Java Programming
* Object-Oriented Programming
* File Handling
* Collections Framework
* Problem Solving
* Git & GitHub
* Project Organization

---

# 👨‍💻 Author

**Atharva Suryawanshi**

BCA Student

GitHub:
https://github.com/Atharva2565-glitch

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

Thank you for visiting this repository!
