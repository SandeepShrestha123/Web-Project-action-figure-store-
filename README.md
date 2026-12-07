# Action Figure Store

A PHP and MySQL e-commerce website for browsing and ordering action figures. This edition documents the project without an online payment gateway.

## Features

- Customer registration and login
- Product browsing and category filtering
- Shopping cart and order placement
- Customer dashboard with order history
- Admin login and product management (add, edit, delete)
- MySQL schema in [`database.sql`](database.sql)

## Requirements

- PHP 8.0+ with the `mysqli` extension
- MySQL 5.7+ or MariaDB
- Apache (XAMPP is suitable for local development)

## Local setup (XAMPP)

1. Copy or clone this repository into your XAMPP `htdocs` folder, for example `C:\\xampp\\htdocs\\actionfig_store`.
2. Start Apache and MySQL from the XAMPP control panel.
3. Import [`database.sql`](database.sql) using phpMyAdmin or the MySQL command line. It creates the `action_figure_store` database and tables.
4. Check the database settings in [`php/db_connect.php`](php/db_connect.php). Defaults are `localhost`, MySQL user `root`, and an empty password (typical XAMPP settings).
5. Open `http://localhost/actionfig_store/` in your browser. Customer registration/login is at `index.php`; admin login is at `admin_login.php`.

## Admin account

The SQL file inserts a starter admin account:

- Email: `admin@store.com`
- Password: `Admin@123`

Change or remove this account after importing the database. Do not deploy the starter credentials to a public or production site.

## Project structure

```text
.
├── index.php                 # Customer registration and login
├── user_dashboard.php        # Store, cart, and customer orders
├── product_detail.php        # Product details
├── admin_login.php           # Admin sign-in
├── admin_dashboard.php       # Product and order administration
├── database.sql              # Database and starter admin account
├── style.css                 # Shared styling
├── php/
│   ├── db_connect.php        # MySQL connection
│   ├── register.php          # Customer registration handler
│   ├── login.php             # Login handler
│   ├── add_to_cart.php       # Cart and order handlers
│   ├── place_order.php
│   └── remove_from_cart.php
└── uploads/                  # Product image uploads
```

## Orders

Customers can submit orders through the site. There is no payment API in this version, so orders are recorded for the store to process separately. The site does not collect online payment details.

## Security note

This is a learning/demo application. Before using it with real customers, replace the starter admin credentials, implement password hashing, review authentication and input handling, restrict uploaded files, use HTTPS, and configure production database credentials outside the repository. The current login and registration handlers store passwords in plain text.

## License

No license has been added yet. Add a `LICENSE` file before publishing if you want to grant others explicit permission to use, modify, or distribute the project.
