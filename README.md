# LibraryX – Library Management & Fine Calculation System

## Introduction

LibraryX is a Python-based library management system built using PyQt5 and SQLite3 that simulates 
real-world library operations including book inventory management, member handling, book issuing,
returns, and automated fine calculation.

---

## Features

### Book Management
- Add books
- Update books
- Delete books
- View books

### Member Management
- Add members
- Update members
- Delete members
- View members

### Issue & Return System
- Issue books with due dates
- Return books
- Maintain issued books records
- Automatic fine calculation on return

### Fine Calculation
- Calculates overdue fines per day

### Reports
- View issued books
- View returned books
- View overdue books
- Fine history tracking

### Dashboard
- Displays real-time counts
- Shows system overview

---

## Tech Stack
- Python
- PyQt5
- SQLite3
- Qt Designer

---

## Screenshots

### Login Screen
![Login Screen](Login_Window.png)

### Main Dashboard
![Main Dashboard](Main_Dashboard.png)

## Logo
![Logo](logo.png)

---

## System Architecture

- Book Management Module
- Member Management Module
- Issue Module
- Return Module
- Fine Calculation Engine
- Reporting Module

---

## How to Run

- Clone or download the repository
- Ensure Python 3 is installed
- Install required dependencies: `PyQt5`
- Ensure the database file is present in the project folder
- Run `login.py`

---

## Notes
- All data is stored using SQLite
- Overdue books are automatically detected
- Fines are calculated based on overdue days
- Dialog-based UI keeps the main dashboard active

---

## Project Purpose

This project was developed as part of an internship to gain hands-on experience with:
- GUI development
- Database-driven applications
- Real-world management system logic

---

## Author

Adesh Prabhune
