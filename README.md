# Eyeconic – E-Commerce Web Application

## Overview

**Eyeconic** is a fully functional e-commerce web application developed using **Django**. This project allows users to browse products, manage carts and wishlists, place orders, and download invoices. It also includes an admin dashboard for managing products, users, and orders.

This project was developed as a **mini-project** for training at **Aesthetix Edutech** under the guidance of **Faculty Name: Athira**.

## Features

### User Features

* User registration and login
* Browse and search products
* Add products to cart and wishlist
* Checkout and place orders
* Download invoices as PDF
* View order history
* Contact support for queries

### Admin Features

* Admin login
* Add, update, delete products
* View all orders and users
* Generate reports (total orders, revenue, recent activity)

## Technology Stack

* **Backend:** Django (Python)
* **Frontend:** HTML, CSS, Bootstrap
* **Database:** SQLite (default for Django)
* **Email:** Django `send_mail` for notifications

## Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/anjana2342/Eyeconic-E-commerce-Web-Application.git
   cd eyeconic
   ```

2. **Create a virtual environment**

   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate     # Windows
   ```


   ```

3. **Apply migrations**

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

4. **Create superuser for admin**

   ```bash
   python manage.py createsuperuser
   ```

5. **Run the server**

   ```bash
   python manage.py runserver
   ```

   Open `http://127.0.0.1:8000/` in your browser.

## Usage

* Users can register, login, browse products, add to cart/wishlist, and place orders.
* Admin can login via `/admin/` to manage products, users, orders, and reports.



---

**Developed by:** Anjana Suresh
**Institute:** Aesthetix Edutech
**Faculty Guide:** Athira
**Project Type:** Mini-project / Training
