# CodeAlpha_EcommerceStore

A simple full-stack e-commerce store built with Django, created for the CodeAlpha Full Stack Development internship (Task 1).

## Features

- **Product catalog** — categories, product detail pages, stock tracking
- **Shopping cart** — session-based cart (add, remove, view running total)
- **User accounts** — sign up, log in, log out (Django's built-in auth)
- **Checkout / order processing** — checkout form, order creation, stock decrement on purchase
- **Order history** — logged-in users can view their past orders
- **Admin panel** — manage products, categories, and orders at `/admin/`

## Tech Stack

- Backend: Django 5/6 (Python)
- Frontend: Django templates + plain HTML/CSS (no JS framework, per task spec)
- Database: SQLite (default, easy to swap for Postgres/MySQL)

## Setup

```bash
# 1. Create and activate a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run migrations
python manage.py migrate

# 4. (Optional) seed sample categories & products
python manage.py seed_data

# 5. Create an admin user
python manage.py createsuperuser

# 6. Run the dev server
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` for the store and `http://127.0.0.1:8000/admin/` for the admin panel.

## Project Structure

```
CodeAlpha_EcommerceStore/
├── ecommerce/          # Project settings, root URLs
├── store/              # Main app: models, views, cart logic, templates
│   ├── models.py       # Category, Product, Order, OrderItem
│   ├── cart.py         # Session-based cart class
│   ├── views.py        # Product listing/detail, cart, checkout, auth
│   ├── forms.py        # Cart form, checkout form, signup form
│   ├── templates/
│   └── management/commands/seed_data.py
├── static/css/style.css
├── requirements.txt
└── manage.py
```

## Notes / Next Steps

- Add product image uploads via the admin panel (`ImageField` is already wired up).
- Swap SQLite for Postgres in `settings.py` for production.
- Consider adding a payment gateway integration (Stripe/Razorpay) before treating this as production-ready — current checkout just records the order.
- For the CodeAlpha submission: push this repo as `CodeAlpha_EcommerceStore` on GitHub, record a short walkthrough video, and post it on LinkedIn tagging @CodeAlpha.
Author: Niraj Kedare
