# 🎓 Student Result Management System

A **console-based Student Result Management System** developed in **C Programming Language** using **Structures** and **File Handling**. This project allows users to manage student academic records efficiently through a menu-driven interface.

---

## 📌 Features

* ➕ Add New Student Records
* ✏️ Update Existing Student Information
* 📋 Display All Student Records
* 🔍 Search Student by Roll Number
* 🏆 Display Top 3 Toppers
* ❌ Delete Student Records
* 💾 Store Data Permanently Using File Handling

---

## 🛠️ Technologies Used

* **Programming Language:** C
* **Concepts Used:**

  * Structures
  * Functions
  * File Handling
  * Conditional Statements
  * Loops
  * Menu-Driven Programming

---

## 📂 Project Structure

```text
Student-Result-Management-System/
│
├── project1.c          # Main source code
├── stu.txt             # Stores student records
├── temp.txt            # Temporary file used for update operations
└── README.md           # Project documentation
```

---

## 🚀 Functional Modules

### 1. Add Student

Allows users to enter:

* Student Name
* Roll Number
* Hindi Marks
* English Marks
* Maths Marks

The program automatically calculates:

* Total Marks
* Percentage
* Grade

---

### 2. Update Student

Users can update:

* Name
* Roll Number
* Hindi Marks
* English Marks
* Maths Marks

Changes are saved using a temporary file and updated records are written back to the main data file.

---

### 3. Show Students

Displays all student records stored in the file, including:

* Name
* Roll Number
* Subject Marks
* Percentage
* Grade

---

### 4. Search Student

Search a student record using the Roll Number and display complete details if found.

---

### 5. Topper List

Displays the:

* 🥇 1st Topper
* 🥈 2nd Topper
* 🥉 3rd Topper

based on the highest percentages.

---

### 6. Delete Student

Delete a student's record permanently using their Roll Number.

---

## 📷 Sample Menu

```text
------------

Main Menu :-

------------

1. Add Student
2. Update Student
3. Show Student
4. Search Student
5. Topper List
6. Delete Student
7. Exit
```

---

## ⚙️ How to Run the Project

### Clone the Repository

```bash
git clone https://github.com/your-username/Student-Result-Management-System.git
```

### Compile the Program

```bash
gcc project1.c -o student
```

### Run the Executable

```bash
student.exe
```

or

```bash
./student
```

---

## 📈 Future Improvements

* User Login & Authentication
* CGPA Calculation
* Additional Subjects Support
* Sorting Student Records
* Better File Management
* Graphical User Interface (GUI)

---

## 👨‍💻 Author

**Siddharth Prajapati**

Passionate about C Programming, Web Development, and building practical projects.

---

⭐ If you found this project helpful, consider giving it a **Star** on GitHub!
