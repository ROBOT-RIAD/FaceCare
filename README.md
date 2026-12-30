# FaceCare Backend

## Project Overview

FaceCare is a Django REST API backend for a skincare and product platform. It provides account and profile management, product discovery, orders and payments, AI-assisted skincare routines, and chat.

The application uses Django REST Framework and PostgreSQL. Daphne serves the Django ASGI application, while Redis supports caching, Celery task queues, and Django Channels.

## Key Features

- User registration, login, JWT authentication, cookie refresh, logout, and OTP-based password recovery.
- User profile and address management.
- Product and category browsing, with admin APIs for catalog management.
- Order creation, order history, checkout status, and Stripe webhook handling.
- AI-generated skincare routines using skin information, uploaded images, and the product catalog.
- Context-aware AI chat using the user's skincare profile, products, and saved routine.
- Real-time notifications over WebSockets.
- Celery background jobs for email, notifications, and Cloudinary image cleanup.
- API documentation through Swagger and ReDoc.

## Architecture

```mermaid
flowchart LR
    Client --> Nginx
    Nginx --> Daphne["Daphne / Django ASGI"]
    Daphne --> PostgreSQL
    Daphne --> Redis
    Daphne --> Cloudinary
    Daphne --> Stripe
    Daphne --> Groq
    Redis --> Celery["Celery workers"]
    Redis --> Beat["Celery Beat"]
    Celery --> PostgreSQL
    Beat --> PostgreSQL
```

- **Nginx** serves the public HTTP entry point and proxies requests to Daphne.
- **Daphne / Django ASGI** handles HTTP APIs and the `/ws/notifications/` WebSocket endpoint.
- **PostgreSQL** stores application data.
- **Redis** is used for the cache, Celery broker, and Channels layer.
- **Celery workers** process email, image, and notification tasks; **Celery Beat** schedules periodic tasks.
- **Cloudinary**, **Stripe**, and **Groq** provide image storage, payment, and AI integrations.
- Django functionality is organized into apps such as `account`, `product`, `category`, `order`, `payment`, `skinintelligence`, `chat`, and `notifications`.

## Quick Start

### Requirements

- Docker Desktop with Docker Compose v2.
- API credentials for integrations you plan to use. `GROQ_API_KEY` is needed for AI chat and skincare routines; Cloudinary, email, and Stripe credentials are needed for their respective features.

### Configure environment

Create a `.env` file in the project root. Add the required Django, PostgreSQL, and Groq settings; add the remaining integration values when needed:

```dotenv
SECRET_KEY=replace-with-a-long-random-secret

DB_NAME=facecare
DB_USER=facecare
DB_PASSWORD=replace-with-a-strong-password
DB_HOST=db
DB_PORT=5432

GROQ_API_KEY=your-groq-api-key

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

EMAIL=
EMAIL_PASSWORD=

STRIPE_SECRET_KEY=
STRIPE_PUBLIC_KEY=
STRIPE_WEBHOOK_SECRET=
FRONTEND_SUCCESS_URL=
FRONTEND_CANCEL_URL=
```

Keep `.env` private and do not commit real credentials. The app's Redis configuration uses the Compose service name `redis`.

### Build and run

Start PostgreSQL and Redis, then wait until both report healthy:

```bash
docker compose up -d --wait db redis
```

Apply database migrations and collect static files:

```bash
docker compose run --rm --no-deps web python manage.py migrate
docker compose run --rm --no-deps web python manage.py collectstatic --noinput
```

Build and start the application and background services:

```bash
docker compose up --build -d
```

Create an admin account if needed:

```bash
docker compose exec web python manage.py createsuperuser
```

The API is available at `http://localhost/`. API documentation is available at:

- Swagger: `http://localhost/swagger/`
- ReDoc: `http://localhost/redoc/`
- Django admin: `http://localhost/admin/`

View service logs with `docker compose logs -f web`. Stop the services with `docker compose down`; this keeps the named database and Redis volumes.
