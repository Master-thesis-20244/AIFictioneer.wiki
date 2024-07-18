# Installation Guide

## Prerequisites
- Python 3
- pip
- git

## Installation Steps
1. Clone the repository:
   `git clone https://github.com/Alireza-Ahmady/AIFictioneer.git`

2. Set up a virtual environment (optional but recommended):
   `python -m venv venv`
   `source venv/bin/activate`

3. Install dependencies:
   `pip install -r requirements.txt`

4. Run migrations:
   `python manage.py migrate`

5. Import initial data (if applicable):
   `python manage.py loaddata initial_data.json`

6. Start the server:
   `python manage.py runserver`

Access the application at `http://localhost:8000`.
