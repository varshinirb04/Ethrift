# Ecommerce

A Django ecommerce prototype with customer and seller accounts, product listings,
search and category filters, product images, carts, and order/shipping handling.

## Run locally

From the repository root, using Python 3.9 or newer compatible with Django 4.2:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cd ecommerce
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser. Press Ctrl+C to stop the server.

The database is local and excluded from Git. A fresh checkout starts without
accounts or products. Register a seller at `/seller_register/`, sign in at
`/seller_login/`, and add products through `/seller_products/`.
Customer registration is available at `/register/`.

For the Django admin, run `python manage.py createsuperuser` from the directory
containing `manage.py`, then visit `/admin/`.

## Project status

This is a development prototype, not a production-ready store. The current
checkout does not verify payments with a payment provider. Seller product
deletion needs an ownership check, and the seller logout route needs correction.
Deployment settings, including the development secret key and debug mode, need
review before deployment. Set `DJANGO_SECRET_KEY` in the environment to override
the development-only fallback. Dependencies are pinned to the locally checked setup;
review and update them before production use. Automated tests are not implemented.

## Checks

From the directory containing `manage.py`:

```bash
python manage.py check
python manage.py makemigrations --check --dry-run
```
