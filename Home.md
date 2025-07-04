# 📘 Quiz Application

A Java-based GUI Quiz Application that allows students to participate in a multiple-choice quiz, stores scores in a MySQL database, and provides a search interface to view past attempts. This application features smooth navigation, real-time score tracking, and persistent user data.

---

## 📦 Features

- 🔑 Roll number login
- ❓ Multiple-choice quiz interface
- 📊 Displays score at the end
- 🔍 Search past scores by roll number
- 🎨 Simple, clean user interface (built using Java Swing)

---

## 🛠️ Technologies Used

- **Java** (Swing for GUI)
- **MySQL** (for score storage)
- **JDBC** (Java Database Connectivity)

---

## 🖼️ Screenshots

### 🔐 Login Screen
![Login](assets/login.png)

### 🧠 Question Page
![Question](assets/question.png)

### 🏁 Score Page
![Score](assets/score.png)

### 🗃️ Database View
![Database](assets/database.png)

> 📌 *Make sure the above image files are saved inside the `assets/` folder and renamed accordingly.*

---

## 📂 Folder Structure

* QuizApplication/
* ├── src/ # Java source files
* │ ├── Login.java
* │ ├── QuizWindow.java
* │ ├── ResultPage.java
* │ ├── ScoreSearch.java
* │ └── DBConnection.java
* ├── assets/ # GUI images/screenshots
* │ ├── login.png
* │ ├── question.png
* │ ├── score.png
* │ └── database.png
* ├── out/ # Compiled class files
* ├── quiz.sql # SQL script to create the database table
* └── README.md # Project documentation