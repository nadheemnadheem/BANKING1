BankApp

A simple Bank Management System built with Python (Flask) and SQLite.
This project provides functionality to manage customers and their transactions through a clean web interface.

Features

Add new customers

View all customers

Update customer details

Delete customers

Add transactions

View transaction history

Tech Stack

Backend: Python (Flask)

Database: SQLite (bank.db)

Frontend: HTML templates (Jinja2 with Flask)

Project Structure
BankApp/
│── app.py                 # Main Flask application
│── bank.db                # SQLite database
│── templates/             # HTML templates
│   ├── index.html
│   ├── add_customer.html
│   ├── update_customer.html
│   ├── delete_customer.html
│   ├── view_customers.html
│   ├── add_transaction.html
│   └── transaction_history.html

Installation & Setup

Clone the repository:

git clone https://github.com/your-username/BankApp.git
cd BankApp


Create and activate a virtual environment (optional but recommended):

python -m venv venv
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate      # On Windows


Install dependencies:

pip install flask


Run the application:

python app.py


Open your browser and go to:

http://127.0.0.1:5000/
