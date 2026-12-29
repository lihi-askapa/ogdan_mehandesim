# Ogdan Mehandesim – Business Website

A production website for **Ogdan Mehandesim**, an Israeli engineering firm offering engineering, project management, supervision, accessibility and infrastructure services. The site is in Hebrew (RTL). I've built and maintained it since 2023.

🌐 **Live site:** https://ogdan-mehandesim.onrender.com/

## What it does

- **Service pages** for each line of business (earth development, urban development, water corporations, supervision and management, accessibility, gardening, fuel and gas, traffic consulting and planning), all rendered from shared Jinja templates.
- **Contact and careers form:** visitors send a message and can attach a CV. The server emails it to the company through **Flask-Mail** (SMTP over TLS).
- **Accessibility statement page** for the site's accessibility compliance.

## Engineering details

- **Stack:** Python, Flask, Jinja2 templates, Flask-Mail, served with **Gunicorn**.
- **Deployment:** deployed from GitHub to **Render**.
- **Health check:** a lightweight `/healthz` endpoint (`Cache-Control: no-store`) for uptime pings that keep the service from going to sleep.
- **Performance:** images and videos are cached in the browser for 7 days, while CSS and JS are revalidated on every load so changes show up right away. Large raw videos are git-ignored, and only web-optimized versions are committed.
- **Safe uploads:** CV uploads are limited to PDF/DOC/DOCX, file names are cleaned with `secure_filename`, and requests are capped at 5 MB with a friendly error message when that's exceeded.
- **Secrets:** mail credentials and `SECRET_KEY` come from environment variables (`.env` locally, never committed). The app warns at startup if a mail setting is missing, without printing the values.

## Project structure

```
run.py                  # Flask app: routes, mail, uploads, caching
app/templates/          # Jinja templates (base layout, pages, services/)
app/static/             # CSS, JS, images and optimized videos
requirements.txt
```

## Run locally

```bash
pip install -r requirements.txt
# .env: MAIL_USERNAME, MAIL_PASSWORD, SECRET_KEY
python run.py
# production: gunicorn run:app
```
