# Café Shop Manager

A web app for running a small café: take orders at the counter, manage the menu and stock, print receipts and see daily sales. Built with **ASP.NET Core MVC (C#)** and **MySQL**.

![Dashboard](screenshots/dashboard.png)

## Features

**For cashiers**
- Point-of-sale screen: tap items to build an order and see the total update as you go
- Discounts (0–50%), cash or card payments, and change worked out automatically
- Printable receipts
- Order history with date and status filters

**For admins**
- Add, edit and hide menu items; set prices and stock
- Cancel an order, which puts its items back into stock
- Sales report: revenue by day, best sellers and sales by category
- Staff accounts: promote cashiers to admin, or disable an account

**Behind the scenes**
- Stock is checked and reduced inside a **database transaction with row locks**, so two cashiers can never sell the same last item
- Prices always come from the database, never from the browser, so they can't be changed from the page
- If a sold item is deleted, it is **hidden instead**, so old receipts and reports stay correct
- Order lines store the item name and price at the time of sale

## Security

- Passwords stored as **salted PBKDF2-SHA256 hashes**, never as plain text
- Every SQL query is **parameterised**, which prevents SQL injection
- **Anti-forgery tokens** on every form, which prevents CSRF
- Role-based access: cashiers can't open admin pages or call admin actions
- A disabled or demoted user is signed out on their next click, not when their login expires
- Login errors don't reveal which usernames exist, and login redirects only go to pages on this site

## Screenshots

| New order | Receipt |
|---|---|
| ![New order](screenshots/new-order.png) | ![Receipt](screenshots/receipt.png) |

| Sales report | On a phone |
|---|---|
| ![Reports](screenshots/reports.png) | ![Mobile](screenshots/mobile-order.png) |

## Tech stack

| Area | Used |
|---|---|
| Back end | C#, ASP.NET Core MVC (.NET 10) |
| Database | MySQL / MariaDB, using the MySqlConnector driver (plain ADO.NET, no ORM) |
| Front end | Razor views, Bootstrap 5, a little vanilla JavaScript |
| Login | ASP.NET Core cookie authentication with roles |
| Tests | xUnit |

## How to run it

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download) and MySQL. XAMPP's MySQL works fine.

1. Start MySQL.
2. Check the connection string in `CafeShopManagement/appsettings.json`. The default works with XAMPP (user `root`, no password):
   ```json
   "CafeDb": "Server=localhost;Port=3306;Database=cafeshop;User ID=root;Password=;"
   ```
3. Run the app:
   ```bash
   cd CafeShopManagement
   dotnet run
   ```
4. Open the address shown in the terminal (normally http://localhost:5037).

On first run, the app creates the `cafeshop` database and its tables, a sample menu and an admin account:

- **Username:** `admin`
- **Password:** `Admin@123` (change it from the user menu after signing in)

New staff can sign up from the login page. They start as cashiers.

To set up the database by hand instead, run `CafeShopManagement/Data/schema.sql` in MySQL Workbench or phpMyAdmin.

## Run the tests

```bash
dotnet test
```

The tests cover the order rules (totals, discounts, rounding, change, stock limits and invalid input) and password hashing.

## Project structure

```
CafeShopManagement/
  Controllers/     Account, Home (dashboard), Products, Orders, Reports, Users
  Data/            Database access: one repository per table, plus schema.sql and first-run setup
  Models/          Entities (User, Product, Order…) and view models with validation rules
  Services/        OrderCalculator (order rules), PasswordHasher, UserClaims
  Views/           Razor pages
  wwwroot/         CSS, JavaScript, Bootstrap
CafeShopManagement.Tests/
  Unit tests for OrderCalculator and PasswordHasher
```

## Database

| Table | Purpose |
|---|---|
| `users` | Staff accounts, with hashed passwords and roles |
| `products` | Menu items: price, stock, category, on sale or hidden |
| `orders` | One row per order: totals, discount, payment, status |
| `order_items` | The items in each order, with name and price copied at the time of sale |

## What I learned

<!-- Write 3–4 lines in your own words, e.g. why the order is saved in a transaction,
why prices are read from the database instead of the form, how cookie login and
roles work in ASP.NET Core, and why passwords are hashed. -->

## Ideas for later

- Upload a photo for each menu item
- Export the sales report to Excel or PDF
- Table numbers and a kitchen order screen
