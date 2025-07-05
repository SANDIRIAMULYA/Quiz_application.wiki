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

## 📷 Screenshots

### 🔐 Login Screen  
<img src="https://github.com/SANDIRIAMULYA/Quiz_application/blob/06160c697913837f1bfc37d09d7a8e3f090191b7/Screenshot%202025-07-04%20235055.png?raw=true" width="600"/>

### 🧠 Question Page  
<img src="https://github.com/SANDIRIAMULYA/Quiz_application/blob/06160c697913837f1bfc37d09d7a8e3f090191b7/Screenshot%202025-07-04%20235121.png?raw=true" width="600"/>

### 🏁 Score Page  
<img src="https://github.com/SANDIRIAMULYA/Quiz_application/blob/06160c697913837f1bfc37d09d7a8e3f090191b7/Screenshot%202025-07-04%20235140.png?raw=true" width="600"/>

### 🗃️ Database View  
<img src="https://github.com/SANDIRIAMULYA/Quiz_application/blob/06160c697913837f1bfc37d09d7a8e3f090191b7/Screenshot%202025-07-04%20235157.png?raw=true" width="600"/>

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
sql
Copy
Edit

---

## 🧪 Database Setup

Run the following SQL in your MySQL database to create the required table:

```sql
CREATE TABLE quiz_scores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    roll_no VARCHAR(20),
    score INT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);

▶️ How to Run the Project

✅ Make sure Java JDK and MySQL are installed.

✅ Clone or download this repository.

✅ Create the table using the above SQL script.

✅ Update your MySQL username, password, and DB name in src/DBConnection.java.

✅ Compile the Java source files:

bash
Copy
Edit
javac -d out src/*.java

✅ Run the application:

bash
Copy
Edit
java -cp out Login