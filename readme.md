# Rumi Press Book Expense Tracker

A Django web application for tracking book distribution expenses at Rumi Press.

## Features

- CRUD operations for book categories (e.g., Business Analytics, Python, Data Science)
- CRUD operations for books (title, author, publication date, category, distribution expenses)
- Import books from CSV spreadsheets
- Expense report visualizing distribution expenses by category

## Installation

1. Install Python 3.8+
2. Install dependencies: `pip install django pandas`
3. Run migrations: `python manage.py migrate`
4. Start server: `python manage.py runserver`

## Usage

- Access the app at http://127.0.0.1:8000/
- Manage categories and books via the navigation
- Import data from CSV with columns: title, author, publication_date, category, distribution_expenses
- View expense report to see totals by category

## Models

- Category: name
- Book: title, author, publication_date, category, distribution_expenses