💿 AlbumLog: A Personal Music Review App

AlbumLog is a simple, database-driven web application built with Flask and MySQL. It allows users to create a secure account, log their personal album reviews, assign a star rating, and automatically fetch album cover art.

This project was built as an exercise in full-stack web development, focusing on database integration, user authentication, and third-party API usage in a clean, modern interface.

✨ Features

Secure User Authentication: Users can register and log in to a personal, session-based account. Passwords are securely hashed.

Dark Mode UI/UX: A clean, music-themed dark mode interface built with CSS.

Album Review Logging: Users can create new reviews, including the album name, artist name, and a text review.

Star Rating System: A mandatory 1-5 star rating system for every review.

Automatic Album Art: Fetches album cover art from the iTunes Search API as the user types, displaying it on the form and on the dashboard.

Persistent Storage: All user and review data is stored in a relational MySQL database.

🛠️ Tech Stack

Backend: Python (Flask)

Database: MySQL

Frontend: HTML5, CSS3 (Static), Vanilla JavaScript

Templating: Jinja2

Python Libraries: flask, mysql-connector-python, werkzeug

📂 Project Structure

AlbumLog_Project/
├── app.py                # Main Flask application logic and routes
├── albumlog_setup.sql    # SQL script to create the database and tables
├── static/
│   └── style.css         # All CSS styles for the dark mode UI
└── templates/
    ├── base.html         # The main layout (header, footer)
    ├── login.html        # User login page
    ├── register.html     # User registration page
    ├── dashboard.html    # Main page displaying all album reviews
    └── add_review.html   # Form for adding a new review (with API search)


🚀 How to Run This Project

1. Prerequisites

Python 3.x

A running MySQL server (like XAMPP, MAMP, or a standalone instance)

2. Installation

Clone or Download: Get a local copy of all the project files.

Install Python Dependencies:

pip install flask mysql-connector-python werkzeug


3. Database Setup

Open MySQL Workbench (or your preferred SQL client) and connect to your local database server.

Run the SQL Script: Open and execute the albumlog_setup.sql file. This will:

Create the albumlog database.

Create the review_users table.

Create the album_reviews table with the correct foreign keys and columns (including rating and image_url).

Check Credentials: Open app.py and ensure the db = mysql.connector.connect(...) block has the correct user and password for your MySQL server.

4. Run the Application

Open your terminal in the AlbumLog_Project/ directory.

Run the Flask application:

python app.py


Open your web browser and go to http://127.0.0.1:5000 to use the app!
