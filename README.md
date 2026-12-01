Flask CRUD App

A simple and efficient CRUD (Create, Read, Update, Delete) web application built using Flask and SQLite. This project demonstrates the basic operations of database management with a clean Flask backend and dynamic web pages.

Features
Create new records
View all records
Update existing records
Delete records
SQLite database integration
Flask routing and templates
Simple and beginner-friendly project structure
Tech Stack
Python
Flask
SQLite
HTML
CSS
Jinja2 Templates
Project Structure
flaskcrudapp/
│
├── static/
│   └── style.css
│
├── templates/
│   ├── index.html
│   ├── add.html
│   ├── edit.html
│
├── app.py
├── database.db
├── requirements.txt
└── README.md
Installation

Clone the repository:

git clone https://github.com/shaliniupreti/flaskcrudapp.git
cd flaskcrudapp

Create a virtual environment (optional but recommended):

python -m venv venv

Activate virtual environment:

Windows
venv\Scripts\activate
Mac/Linux
source venv/bin/activate

Install dependencies:

pip install -r requirements.txt

Run the Flask application:

python app.py
Application Workflow
User Interface
      ↓
Flask Routes
      ↓
CRUD Operations
      ↓
SQLite Database
      ↓
Updated Records Displayed
CRUD Operations
Create

Add new records to the database.

Read

Display all stored records.

Update

Modify existing records.

Delete

Remove records from the database.

Example Use Cases
Student Management System
Employee Record Management
Contact Management App
Inventory Tracking
Beginner Flask Learning Project
Screenshots

Add screenshots of your application here

screenshots/
├── homepage.png
├── add-record.png
├── edit-record.png
└── database-view.png
Future Improvements
User Authentication
Search and Filter Functionality
Pagination
REST API Integration
Responsive UI Design
Deployment on Cloud Platforms
Learning Outcomes

This project helps in understanding:

Flask Framework Basics
Database Integration with SQLite
CRUD Operations in Web Applications
HTML Templates with Jinja2
Backend Development using Python
Contributing

Contributions are welcome.

Fork the repository
Create a feature branch
Commit your changes
Push to your branch
Open a Pull Request
License

This project is licensed under the MIT License.
