# Hostel Management System

A PHP and MySQL web application for managing hostel operations, including student registration, room and course management, bookings, and administrator oversight.

## Features

- Admin dashboard with hostel activity summaries
- Room and course management
- Room availability checks and booking management
- Student registration, accounts, and profile pages
- Student area for viewing hostel information

## Requirements

- PHP with PDO MySQL support
- MySQL or MariaDB
- Apache or another PHP-enabled web server

## Setup

1. Create a database named `hostelmsphp`.
2. Import `DATABASE FILE/hostelmsphp.sql` into that database.
3. Update the database host, username, password, and database name in `includes/pdoconfig.php`.
4. Place the project in your web server's document root and open it through the local server.

The original archive includes repeated demo-credential note files and populated database records; those are omitted from this repository. The included SQL file contains the database structure only. Change any default administrator credentials before using the application.

## Project contents

- `admin/` — administrator pages
- `student/` — student pages
- `includes/` — shared PHP and database configuration
- `DATABASE FILE/` — database schema and sample data
- `assets/` and `dist/` — frontend styles, scripts, and images
