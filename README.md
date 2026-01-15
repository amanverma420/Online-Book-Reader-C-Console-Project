# 📚 Online Book Reader — C++ Console Project

## 📝 Project Description

The **Online Book Reader** is a console-based C++ application that simulates a simple online reading platform.

It supports:
- Admin users who manage books and users.
- Customer users who browse books and maintain reading sessions.

The goal of this project is to practice:
- Object Oriented Design (OOD)
- Separation of responsibilities
- Clean code and scalability
- Real-world system modeling in C++

---

## 🎯 Features

### 👤 User Types

| User Type | Capabilities |
|----------|-------------|
| Admin | Add books, manage users |
| Customer | Read books, manage reading sessions |

---

### 🔹 Admin Features

- Login (admins are pre-created in memory).
- Add new books to the system.
- (Optional future) Edit/Delete/Search books.
- (Optional future) Approve new user registrations.

---

### 🔹 Customer Features

- Login / Sign up.
- View profile information.
- List all available books.
- Start reading a book (creates a session).
- Navigate through book pages:
  - Next page
  - Previous page
- Stop reading (session is saved).
- View previous sessions and resume reading.
- Can have multiple sessions of the same book.

---

## 📖 Reading Session Behavior

- Each session stores:
  - Book ID
  - Current page
  - Total pages
- A user can have multiple sessions for the same book.
- Sessions persist during program execution (in memory).
- On logout and login again, sessions remain visible.

---

## ⚙️ Functional Requirements

- Two user roles: Admin and Customer.
- Only one user logged in at a time (no parallel sessions).
- No parallel reading sessions for the same user at the same moment.
- Input is assumed to be valid (no spaces, proper values).

---

## ⚙️ Non-Functional Requirements

- Usable and easy to understand.
- Secure and reliable structure.
- Maintainable and extensible design.
- Performance suitable for console simulation.
- Scalable design (for future enhancements).

---

## 🧩 Design Approach

- Object-oriented design:
  - Classes like `User`, `Admin`, `Customer`, `Book`, `Session`, `System`
- Separation of concerns:
  - Business logic separated from UI logic.
- In-memory storage using STL containers.
- Single program run (no persistence unless extended).

---

## 🛠 Technologies Used

- Language: **C++**
- STL: `vector`, `map`, `unordered_map`, etc.
- Console I/O

---

## 🚀 How to Run

### 1️⃣ Compile

g++ -std=c++17 -o online_reader main.cpp


2️⃣ Run
bash
Copy code
./online_reader
(On Windows: online_reader.exe)

📜 License
This project is for educational purposes only.
