# PHP University ERP System

A role-based campus management system built with Core PHP and MySQL. It brings seven university departments into one platform, with separate student and admin portals.

## Modules
1. Examination Management: exam scheduling and result processing
2. Fee Management: fee tracking and payment records
3. ID Management: student and staff ID generation
4. Leave Management: leave applications and approval workflow
5. Scholarship Management: application tracking and disbursement records
6. Student Grievance System: complaint tickets and resolutions
7. Student Info Management: central student records

## User roles
- Admin: [what admins can do]
- Student: [what students can do]
- Staff (if any): [what staff can do]

## Tech stack
Core PHP, MySQL, HTML, CSS, JavaScript

## How to run
1. Install XAMPP and start Apache and MySQL.
2. Copy this project into the `htdocs` folder.
3. Create a database named `[db name]` in phpMyAdmin and import `database.sql`.
4. Update the database settings in `[config file path]`.
5. Open `http://localhost/php-university-erp-system`.

## Demo login (sample data only)
- Admin: [username] / [password]
- Student: [username] / [password]

## Screenshots
(add 3 to 4 images: login, dashboard, one module)

## What I'd improve next
- Use prepared statements and password hashing everywhere
- Add input validation and role-based access checks
