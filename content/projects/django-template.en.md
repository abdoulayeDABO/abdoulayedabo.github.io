---
title: "Full-stack Django Template"
description: "A ready-to-use Django template to start a complete web application: accounts, profiles, emails and Docker deployment."
project: "django-template"
github: "https://github.com/abdoulayeDABO/Full-stack-django-template"
---

## What the template includes

- **User accounts**: signup, login, logout, password reset and change via email.
- **Profile**: edit information and profile photo.
- **Soft account deletion**: the account is disabled but data is kept.
- **Lightweight frontend with no build step**: Alpine.js for interactions, HTMX for partial updates, Tailwind CSS via CDN.
- **Background tasks**: Celery and Redis send emails without blocking the user.
- **Images**: local storage or Amazon S3 with `django-storages`.
- **Tests**: test suite using the Django test runner.

## Deployment

The whole stack runs with **Docker Compose**: Nginx as reverse proxy, Gunicorn for Django, PostgreSQL, Redis and a Celery worker. Configuration is handled through a `.env` file, and guides cover local development and production deployment.

## Usage

1. Clone the repository or use it as a template.
2. Copy `.env.example` to `.env` and fill in your values.
3. Follow `development.md` for local setup, then `deployment.md` for production.

```bash
python manage.py test
```

**Stack:** Django, Python, PostgreSQL, Redis, Celery, Docker, Template.
