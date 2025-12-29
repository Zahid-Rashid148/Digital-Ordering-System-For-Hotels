# Hotel Management System

A Django-based web application for managing hotel operations including food ordering, kitchen management, and admin controls.

## Table of Contents
- [Features](#features)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Database Setup](#database-setup)
- [API Endpoints](#api-endpoints)

## Features

- **Customer View**: Browse menu and place food orders
- **Admin/Chef Login**: Manage menu items and view orders
- **Kitchen View**: Track and manage order preparation
- **Order Management**: Complete order lifecycle from placement to delivery
- **Menu Management**: Add, update, and delete food items
- **Database Integration**: SQLite database for persistent data storage

## Project Structure

```
hotel_system/
├── db.sqlite3                 # SQLite database file
├── manage.py                  # Django management script
├── food/                      # Main Django app
│   ├── models.py             # Database models
│   ├── views.py              # Application views
│   ├── urls.py               # URL routing
│   ├── admin.py              # Django admin configuration
│   ├── management/
│   │   └── commands/
│   │       └── seed_data.py  # Database seeding script
│   ├── migrations/           # Database migration files
│   ├── static/               # Static files (CSS, JS, images)
│   │   └── food/
│   │       └── dishes/       # Dish images
│   └── templates/            # HTML templates
│       └── food/
│           ├── base.html                 # Base template
│           ├── customer_view.html        # Customer interface
│           ├── admin_view.html           # Admin dashboard
│           ├── kitchen_view.html         # Kitchen interface
│           ├── login.html                # Login page
│           ├── admin_chef_login.html    # Chef login page
│           └── admin_menu_form.html     # Menu management form
├── hotel_system/             # Django project settings
│   ├── settings.py          # Project settings
│   ├── urls.py              # Main URL configuration
│   ├── wsgi.py              # WSGI application
│   └── asgi.py              # ASGI application
└── README.md                 # This file
```

## Requirements

- Python 3.8+
- Django 6.0
- SQLite3 (included with Python)

### Dependencies
- asgiref>=3.9.1
- sqlparse>=0.5.0
- tzdata

## Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd MinorProject-main
```

### 2. Create Virtual Environment
```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**On Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
```

**On Windows (Command Prompt):**
```bash
venv\Scripts\activate
```

**On macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install --upgrade pip
pip install django
```

## Usage

### 1. Navigate to Project Directory
```bash
cd hotel_system
```

### 2. Run Database Migrations
```bash
python manage.py migrate
```

### 3. Seed Sample Data (Optional)
```bash
python manage.py seed_data
```

### 4. Create Superuser (Admin Account)
```bash
python manage.py createsuperuser
```

### 5. Start Development Server
```bash
python manage.py runserver
```

The application will be available at `http://localhost:8000/`

## Database Setup

### Initial Migration
The project includes migration files for the `Order` model:
- `0001_initial.py` - Initial database schema
- `0002_order_table_no.py` - Add table_no field
- `0003_remove_order_table_no_orderitem_table_no.py` - Remove duplicate fields
- `0004_remove_orderitem_table_no_order_table_no.py` - Clean up schema

### Seed Data
Run the seed_data command to populate the database with sample menu items:
```bash
python manage.py seed_data
```

## API Endpoints

### Customer Routes
- `/` - Home page / Customer view
- `/login/` - Customer login

### Admin/Chef Routes
- `/admin-login/` - Admin/Chef login
- `/admin/` - Admin dashboard
- `/kitchen/` - Kitchen view for order tracking

### Admin Panel
- `/admin/` - Django admin interface (requires superuser)

## Models

### Order Model
- `order_id` - Unique order identifier
- `customer_name` - Name of the customer
- `table_number` - Table assignment
- `status` - Order status (pending, preparing, ready, served)
- `created_at` - Order creation timestamp
- `updated_at` - Last update timestamp

### OrderItem Model
- `order` - Foreign key to Order
- `dish_name` - Name of the dish
- `quantity` - Number of items
- `price` - Price per item

## Development Notes

- The project uses Django's built-in ORM for database operations
- Static files for dish images are located in `static/food/dishes/`
- Templates use Django templating engine with base template inheritance
- SQLite database is suitable for development; consider PostgreSQL for production

## License

This project is provided as-is for educational purposes.