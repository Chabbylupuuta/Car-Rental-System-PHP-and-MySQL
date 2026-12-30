<div align="center">

# 🚗 Car Rental System

### A simple PHP & MySQL car rental management website

[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

</div>

## ✨ About the Project

**Car Rental System** is a lightweight web application for browsing available vehicles, submitting hire requests, and managing rental operations from an admin dashboard. It was created as a PHP/MySQL university web project and is easy to run locally for learning and demonstration.

## 🎯 Features

### For customers
- 🏎️ Browse available cars and view hire prices
- 📋 View vehicle details, capacity, make, and model
- 📝 Submit personal details to begin a rental request
- 💳 Proceed to a booking/payment step
- 💬 Send messages to the administrator

### For administrators
- 🔐 Secure session-based admin area
- 🚙 Add and manage vehicles
- ✅ Review and approve hire requests
- 📩 View and delete customer messages
- 🖨️ Print request and message data

## 🧰 Built With

- **PHP** — server-side application logic
- **MySQL** — database and data storage
- **HTML5 & CSS3** — layout and presentation
- **JavaScript & jQuery** — interactive browser behavior

## 📁 Project Structure

```text
.
├── admin/                 # Administrator dashboard and management pages
├── cars/                  # Vehicle images
├── css/                   # Stylesheets
├── db/cars.sql            # Database schema and starter data
├── img/                   # Website images
├── includes/
│   ├── config.php         # Database connection settings
│   └── footer.php         # Shared footer content
├── js/                    # JavaScript files
├── account.php            # User account page
├── book_car.php           # Car booking page
├── index.php              # Public vehicle listing
├── login.php              # Administrator login
├── pay.php                # Payment/booking page
└── signup.php             # Customer signup page
```

## 🚀 Getting Started

### Prerequisites

Install one of the following local PHP/MySQL stacks:

- [XAMPP](https://www.apachefriends.org/)
- [WAMP](https://www.wampserver.com/)
- [MAMP](https://www.mamp.info/)

You will also need:
- PHP **7.4 or newer** (PHP 8 is recommended)
- MySQL or MariaDB
- The PHP `mysqli` extension

### 1. Clone the repository

```bash
git clone https://github.com/Chabbylupuuta/Car-Rental-System-PHP-and-MySQL.git
cd Car-Rental-System-PHP-and-MySQL
```

### 2. Import the database

1. Start Apache and MySQL.
2. Open [phpMyAdmin](http://localhost/phpmyadmin).
3. Create a database named `cars`.
4. Import `db/cars.sql`.

You can also use the MySQL command line:

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS cars;"
mysql -u root -p cars < db/cars.sql
```

### 3. Configure the database

Open `includes/config.php` and update the values for your local server:

```php
$host = "localhost";
$user = "root";
$pass = "";
$db = "cars";
```

### 4. Run the application

#### Using XAMPP/WAMP/MAMP

Move or copy the project folder into your web server's document root:

- XAMPP: `htdocs/`
- WAMP: `www/`
- MAMP: `htdocs/`

Then visit:

```text
http://localhost/Car-Rental-System-PHP-and-MySQL/
```

#### Using PHP's development server

```bash
php -S localhost:8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

## 🔑 Demo Admin Login

The database seed includes a sample administrator account:

| Field | Value |
| --- | --- |
| Username | `admin` |
| Password | `admin` |

> ⚠️ **Security notice:** These credentials are for local development only. The project stores the demo admin password in plaintext and uses unprepared SQL queries. Change the credentials and use password hashing plus prepared statements before deploying to a public server.

## 🗺️ Application Flow

1. The customer opens the home page and browses available vehicles.
2. The customer selects a car to view and submit a rental request.
3. The request is stored in the MySQL database.
4. An administrator logs in to review pending requests.
5. The administrator approves requests and manages the vehicle inventory.

## 📸 Pages

- `/index.php` — vehicle catalog
- `/book_car.php?id=1` — sample car booking page
- `/signup.php` — customer registration
- `/login.php` — administrator login
- `/admin/index.php` — administrator dashboard
- `/admin/add_vehicles.php` — vehicle management
- `/admin/client_requests.php` — hire request management

## 🤝 Contributing

Contributions are welcome:

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/my-improvement
   ```

3. Commit your changes.
4. Open a pull request.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 👤 Author

Created and maintained by [Chabbylupuuta](https://github.com/Chabbylupuuta).
