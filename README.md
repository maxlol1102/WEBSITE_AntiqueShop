# Antique Shop & Auctions

An online antique store with upcoming-auction listings, built in **PHP + MySQL** in 2021. Customers browse antiques, add them to a cart and check out; they can also follow upcoming auctions. Admins manage products, brands, types, auctions and invoices.

![Home page](docs/images/home.jpg)

<table>
  <tr>
    <td width="50%"><img src="docs/images/auctions.jpg" alt="Upcoming auctions"></td>
    <td width="50%"><img src="docs/images/admin-auctions.jpg" alt="Admin: manage auctions"></td>
  </tr>
  <tr>
    <td><b>Auctions</b>: upcoming auctions with location, date and description.</td>
    <td><b>Admin</b>: manage products, brands, types, auctions and invoices.</td>
  </tr>
</table>

## Features

**Customer** (`customer/`)
- Home page with slider and featured products, product list and product detail
- Search, register and login
- Cart (add, change quantity, remove) and checkout
- Upcoming auctions list and auction detail

**Admin** (`admin/`)
- Admin login
- CRUD for products, brands, product types and auctions
- Invoice list with order status updates

## Stack

PHP (procedural, `mysqli`) · MySQL / MariaDB · Bootstrap · DataTables

## Run locally

1. Install XAMPP (PHP 8 + MariaDB) and start MySQL.
2. Create a database named `btec-c01` and import `btec-c01.sql` (8 products, 3 auctions).
3. Put the folder in `htdocs` (or run `php -S localhost:8000` inside it) and open `index.php`, which redirects to `customer/home.php`. The admin area is at `admin/login.php`.

Database settings are in `customer/connect.php` and `admin/connect.php` (`root`, no password).

## Notes

A learning project, not production-ready: SQL queries are built by string concatenation (open to SQL injection) and admin passwords use unsalted MD5. Product photos were linked from other websites and many of those links no longer work, so product cards show broken images.
