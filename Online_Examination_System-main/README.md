📝 Online Examination System

📌 Project Overview

The Online Examination System is a role-based web application developed using PHP, MySQL, HTML, CSS, and JavaScript.
It enables students to take quizzes and view their results on a real-time leaderboard, while faculty members can create, update, and manage quizzes efficiently.

This project is built to run on XAMPP Server with MySQL database managed via phpMyAdmin.

🎯 Features
👨‍🎓 Student Features:

1. Sign up and log in securely.
2. View available quizzes.
3. Attempt quizzes with multiple-choice questions.
4. View scores and performance on a leaderboard.

👩‍🏫 Faculty Features:

1. Register and log in to their dashboard.
2. Create quizzes with multiple questions and options.
3. Manage quizzes (add, update, delete questions).
4. View students’ scores and leaderboard.

⚙️ Common Features:

1. Secure authentication with session management.
2. Password reset via PHPMailer (SMTP).
3. Responsive user interface with HTML, CSS, and Bootstrap.
4. Centralized database using MySQL.

🛠️ Tech Stack:

1. Frontend: HTML5, CSS3, JavaScript, Bootstrap
2. Backend: PHP 7+
3. Database: MySQL (via phpMyAdmin in XAMPP)
4. Mail Service: PHPMailer (for password recovery / OTP)
5. Server: Apache (XAMPP Control Panel)

📂 Project Structure:
Online_Examination_System/
│── sql.php              # Database connection file
│── index.php            # Login page (entry point)
│── register.php         # User registration
│── student/             # Student-related pages (dashboard, quiz, results)
│── faculty/             # Faculty-related pages (dashboard, quiz management)
│── reset.php            # Forgot password (PHPMailer integration)
│── upatepw.php          # OTP verification & password reset
│── footer.php           # Footer for all pages
│── header.php           # Header for navigation
│── assets/              # CSS, JS, images
│── database/            # SQL dump file for phpMyAdmin

⚡ Installation & Setup Guide:

step 1: Install XAMPP
Download and install XAMPP
Start Apache & MySQL
Open XAMPP Control Panel → Start Apache and MySQL.

step 2: Clone the Repository

git clone https://github.com/Sanath-Devadiga/Online_Examination_System.git


step 3: Move Project to htdocs

Copy the project folder into: C:\xampp\htdocs\


step 4: Setup Database in phpMyAdmin

Open http://localhost/phpmyadmin


step 5: 
Create a new database named: Online-Examination-System


step 6:
Import the SQL dump file from /database/ into phpMyAdmin.

step 7:Configure Database Connection

In sql.php, ensure the settings match your XAMPP setup:

$host = "localhost";
$user = "root";
$ps   = "";
$project = "DBMS-MINI-Project";


step 8: Run the Project

Open in browser:
http://localhost/Online-Examination-System/

