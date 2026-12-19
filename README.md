# Bose Service Centre — Service Booking & E-Commerce Platform

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Django 5.1](https://img.shields.io/badge/Django%205.1-092E20?style=flat-square&logo=django&logoColor=white) ![DRF](https://img.shields.io/badge/DRF-A30000?style=flat-square&logo=django&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Cashfree](https://img.shields.io/badge/Cashfree-6933D3?style=flat-square&logo=razorpay&logoColor=white)

A production Django platform built for an authorised Bose service centre in Mumbai. Customers can buy
genuine Bose spares and accessories, book onsite or offsite repair visits, and pay online — while staff
manage orders, inventory imports and appointments from a customised admin.

> The original production deployment is offline following organisational changes at the client. The
> codebase is complete and can be redeployed on request.

---

## Screenshots

<img width="100%" alt="Home page" src="https://github.com/user-attachments/assets/1b1fdf83-5ec7-40f8-9a53-1c57744513a3" />
<p align="center"><em>Home page</em></p>

<img width="100%" alt="Service booking" src="https://github.com/user-attachments/assets/86a26c75-d46e-423b-8a3f-9f5ec014c733" />
<p align="center"><em>Service booking</em></p>

<img width="100%" alt="Admin dashboard" src="https://github.com/user-attachments/assets/afca2932-efcd-42b2-859b-f17966e2f5e7" />
<p align="center"><em>Admin dashboard</em></p>


---

## What It Does

**Shop**
- Product catalogue with categories, colour variants and multi-image galleries
- Cart, wishlist, Buy Now, checkout and order history
- Product reviews with like / unlike

**Service booking**
- Onsite (technician visit) and offsite (drop-off) repair appointments
- Admin can manually disable dates/slots when the centre is unavailable

**Payments**
- Cashfree payment gateway integration
- Payment status is confirmed from the gateway's server-side response before an order is marked paid,
  preventing duplicate or mismatched orders

**Operations**
- Bulk product import from CSV using Pandas
- PDF bills generated with WeasyPrint
- Google review fetching (Selenium / Playwright) shown on product pages
- Scheduled database backups
- Email notifications for orders and bookings

**SEO**
- Slug-based URLs, XML sitemap, `robots.txt`
- Location landing pages (e.g. *Bose service center in Andheri*) and blog content

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 5.1, Django REST Framework, SimpleJWT |
| Database | MySQL |
| Frontend | Django templates, HTML, CSS, JavaScript, Bootstrap |
| Payments | Cashfree Payment Gateway |
| Data / Docs | Pandas (CSV import), WeasyPrint (PDF invoices) |
| Automation | Selenium, Playwright (review scraping), `schedule` (backups) |
| Deployment | Linux VPS, Gunicorn, Nginx, Let's Encrypt |

---

## Architecture

```
myproject/          Django project: settings, root URLs, WSGI/ASGI
myapp/
  models.py         User, ItemDetail, TypeColor, Cart, Order, Wishlist, Review,
                    onsite/offsite visit, payment status, ManualDisabled ...
  views.py          Catalogue, cart, checkout, booking and payment views
  serializers.py    DRF serializers for JSON endpoints
  sitemaps.py       SEO sitemap
  utils/            Helpers (PDF, scraping, email)
  templates/        Page templates
  static/           CSS, JS, images
```

**Order flow:** Cart → Checkout → Order created (pending) → Cashfree session → customer pays →
return URL handler verifies status with Cashfree → order marked paid → bill PDF + email.

---

## Local Setup

**Prerequisites:** Python 3.10+, pip, MySQL server

```bash
git clone https://github.com/Shivam-123-yadav/KlickIT-Bose-Service-Center.git
cd KlickIT-Bose-Service-Center

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Configuration

Secrets are read from environment variables, never committed. Copy the template and fill it in:

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django cryptographic signing key |
| `DJANGO_DEBUG` | `True` locally, `False` in production |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated hostnames, e.g. `localhost,127.0.0.1` |

Database connection settings (`NAME`, `USER`, `PASSWORD`, `HOST`) live in the `DATABASES` block of
`myproject/settings.py`. Create the database first:

```sql
CREATE DATABASE boseservicecentre CHARACTER SET utf8mb4;
```

### Run

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ (admin panel at `/admin/`).

---

## Deployment

Runs behind Gunicorn and Nginx over HTTPS with `DJANGO_DEBUG=False` and `DJANGO_ALLOWED_HOSTS` set to
the production domain. Static files are served by Nginx after `python manage.py collectstatic`.

---

## Author

**Shivam Yadav** — Python / Django Developer · [GitHub](https://github.com/Shivam-123-yadav)

This repository is shared for portfolio purposes.
