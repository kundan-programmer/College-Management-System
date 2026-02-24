
# 🎓 College Management System

A fully functional **College Management System** developed using **HTML, CSS, JavaScript, PHP, and MySQL**.  
This system helps manage students, teachers, parents, subjects, attendance, exams, and more with secure login access.


## 🚀 Features

- 🔐 Multi-User Login System (Admin / Student / Teacher / Parent)
- 👨‍🎓 Student Management (Add, Update, Delete, View)
- 👩‍🏫 Teacher Management
- 👨‍👩‍👧 Parent Management
- 📚 Subject & Class Management
- 📅 Attendance Management
- 📝 Exam & Result Management
- 📢 Notice Board System
- 📊 Dashboard with Statistics
- 🗄️ Full CRUD Operations
- 🔒 Session-based Authentication


## 🛠️ Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP
- **Database:** MySQL
- **Server:** XAMPP (Apache)

---

## 🏗️ System Architecture

User → Browser → PHP Backend → MySQL Database → Response → Browser

---

## 🔑 User Roles

### 👨‍🎓 Student
- View personal details
- Check attendance
- View exam results
- See notices

### 👩‍🏫 Teacher
- Manage students
- Update attendance
- Upload results
- View schedules

### 👨‍👩‍👧 Parent
- View student progress
- Check attendance
- View exam performance

### 👨‍💼 Admin
- Full access to all modules
- Manage users
- Perform all CRUD operations

---

Setup Instruction

01. Create new MySQL database 'schoolnew' and import provided schoolnew.sql file.
02. Put all files and folders in your host's public directory.

Login Credentials

* Teacher Login - Email: teacher@gmail.com Password:1234
* Student Login - Email: student@gmail.com Password:1234
* Parent Login - Email: parent@gmail.com Password:1234

# Screenshots

![Login Page](Screenshots/login.png)

***


![Attendance](Screenshots/attendance.jpeg)

***

![Class room](Screenshots/class-room.jpeg)

***

![Dashboard](Screenshots/dashboard.jpeg)

***

![Exam](Screenshots/exam.jpeg)

***

![Exam Result](Screenshots/exam-result.jpeg)

***

![Notice](Screenshots/notice.jpeg)

***

![Parents](Screenshots/parents.jpeg)

***

![Schedule](Screenshots/schedule.jpeg)

***

![Student](Screenshots/student.jpeg)

***

![Admin Dashboard](Screenshots/subject.jpeg)

***

![Teacher](Screenshots/teacher.jpeg)

***

![Users](Screenshots/users.jpeg)


## 📌 How to Run the Project

1. Install XAMPP
2. Start Apache & MySQL
3. Import database into phpMyAdmin
4. Place project folder inside `htdocs`
5. Open browser and run: http://localhost/your-folder-name