# Online Library Management System

Undergraduate project (2021). A PHP and MySQL web application for running a college library, with separate portals for students and librarians.

**Credit:** built on the open-source [PHPGurukul](https://phpgurukul.com/) *Online Library Management System* project, which I set up and worked through as a learning exercise.

> Archived: this is early academic work, kept for reference. For my current data and analytics work, see the pinned repositories on my [profile](https://github.com/Prabudh28).

## Features

- **Students:** sign up, log in, view and update their profile, see the books issued to them, change or reset their password.
- **Admin (librarian):** dashboard; manage books, authors and categories; issue and return books; view registered students.

## Stack

PHP (PDO) · MySQL · Bootstrap · jQuery DataTables

## Run Locally

1. Import `sql file/library.sql` into MySQL.
2. Set the database credentials in `library/includes/config.php` and `library/admin/includes/config.php`.
3. Serve the `library/` folder with PHP (for example, XAMPP).
