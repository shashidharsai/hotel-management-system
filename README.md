# Hotel Blue Bird — Hotel Management System

> **PHP · MySQL · Bootstrap 5 · Apache**  
> A full-stack web-based hotel management system with guest-facing booking and an admin control panel.

---

## Overview

**Hotel Blue Bird** is a web-based hotel management system built with PHP and MySQL. It provides a public-facing landing page where guests can register and book rooms, and a dedicated admin panel for staff to manage rooms, bookings, payments, and staff records. The system supports invoice generation, booking confirmations, and a profit analytics dashboard.

---

## Features

### Guest / Public Side
- Animated landing page with hotel image carousel and amenity showcase
- User registration and login (session-based auth)
- Browse available rooms by type (Superior, Deluxe, Guest House, Single)
- Online room booking with check-in / check-out date selection

### Admin Panel
- **Dashboard** — live stats for total bookings, rooms, and staff; profit chart by date; room-type booking breakdown
- **Room Management** — add/remove rooms, set room type, bed type, and pricing
- **Room Bookings** — view all bookings, confirm or cancel, edit booking details
- **Payments** — track payments, compute final totals, delete records
- **Staff Management** — add and remove staff entries
- **Invoice Print** — generate and print booking invoices
- **Export Data** — export booking data

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.x |
| Database | MySQL / MariaDB (via `mysqli`) |
| Frontend | HTML, CSS, JavaScript |
| UI Framework | Bootstrap 5 |
| Animations | AOS (Animate On Scroll) |
| Alerts | SweetAlert |
| Loading bar | Pace.js |
| Icons | Font Awesome 6 |
| Web Server | Apache (httpd) |

---

## Project Structure

```
Hotel-Management-System/
├── index.php                  # Guest login / registration page (carousel + auth)
├── home.php                   # Guest home — room listings and amenities
├── logout.php                 # Session destroy + redirect
├── config.php                 # DB connection (host, user, password, database)
├── bluebirdhotel.sql          # Full DB schema + seed data
├── setup.sh                   # One-command install script (Rocky Linux / dnf)
│
├── admin/
│   ├── admin.php              # Admin login
│   ├── dashboard.php          # Stats overview + profit chart
│   ├── room.php               # Add/manage rooms
│   ├── roomdelete.php         # Delete a room
│   ├── roombook.php           # View all bookings
│   ├── roombookedit.php       # Edit a booking
│   ├── roombookdelete.php     # Delete a booking
│   ├── roomconfirm.php        # Confirm a booking
│   ├── payment.php            # Payment records
│   ├── paymantdelete.php      # Delete a payment
│   ├── invoiceprint.php       # Print invoice for a booking
│   ├── exportdata.php         # Export booking data
│   ├── staff.php              # Staff management
│   ├── staffdelete.php        # Remove staff
│   ├── logout.php             # Admin logout
│   ├── css/                   # Admin-specific stylesheets
│   └── javascript/            # Admin-specific JS (room booking logic)
│
├── css/                       # Global stylesheets (home, login, flash)
├── javascript/                # Global JS
├── image/                     # Hotel photos, logo, amenity images, icons
└── redmiimg/                  # Additional image assets
```

---

## Database Schema

The `bluebirdhotel` database contains six tables:

| Table | Purpose |
|---|---|
| `signup` | Guest user accounts (registration data) |
| `emp_login` | Admin / staff login credentials |
| `room` | Room inventory (type, bed, price, availability) |
| `roombook` | Booking records (guest, room, check-in/out dates, status) |
| `payment` | Payment records linked to bookings |
| `staff` | Staff directory |

---

## Setup & Installation

### Option A — Automated (Rocky Linux)

```bash
# Run as root
bash setup.sh
```

This installs Apache, MySQL, PHP (with required extensions), imports the database, copies the project to `/var/www/html/`, and starts all services.

Access at: `http://localhost/Hotel-Management-System/index.php`

### Option B — Manual (any LAMP/WAMP/XAMPP stack)

**Prerequisites:** Apache, MySQL/MariaDB, PHP 8.x with `mysqli`, `gd`, `curl`, `zip`, `mbstring` extensions.

1. **Clone / copy** the project into your web server's root (e.g. `/var/www/html/` or `htdocs/`):
   ```bash
   cp -r Hotel-Management-System/ /var/www/html/
   ```

2. **Import the database:**
   ```bash
   mysql -u root -p < bluebirdhotel.sql
   ```
   This creates the `bluebirdhotel` database, a `bluebird_user` MySQL user, and all tables with sample data.

3. **Configure DB credentials** in `config.php` if needed:
   ```php
   $server   = "localhost";
   $username = "bluebird_user";
   $password = "password";
   $database = "bluebirdhotel";
   ```

4. **Restart Apache** and visit:
   ```
   http://localhost/Hotel-Management-System/index.php
   ```

### Default Credentials

| Role | Username | Password |
|---|---|---|
| Admin | *(see `emp_login` table in DB)* | *(see DB)* |
| Guest | Register via the homepage | — |
