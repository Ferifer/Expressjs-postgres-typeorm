# Field Booking REST API (Express.js + PostgreSQL + TypeORM)

REST API for a **sports field (mini-soccer / futsal) booking system**: users register and log in,
admins manage fields, and users create bookings with duration, price, and payment status.

## Features

- **Authentication**: register and login with JWT, passwords hashed with bcrypt
- **Input validation** with `express-validator` (email format, strong password rules)
- **Protected routes**: field management requires a valid Bearer token
- **Bulk operations**: create, update, and delete many fields in one request
- **Soft delete** and automatic `created_at` / `updated_at` timestamps
- **Relational data model** with TypeORM (users ↔ bookings ↔ fields)
- Repository pattern to keep database logic out of route handlers

## Tech Stack

Node.js · Express.js · PostgreSQL · TypeORM · JWT · bcrypt · express-validator

## Data Model

```
users (1) ──< booking >── (1) lapangan (field)
```

| Entity | Key fields |
|---|---|
| `users` | name, email (unique), password, address, type (`member` / `general` / `admin`) |
| `lapangan` (field) | name, address, type (`mini` / `medium` / `large`), price |
| `booking` | user_id, lapangan_id, duration, total_price, order_date, payment_status |

## API Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/register` | Register a new user | – |
| POST | `/login` | Log in and receive a JWT | – |
| GET / POST | `/users` | List / create users | – |
| GET / PUT / DELETE | `/users/:id` | Get / update / delete a user | – |
| GET / POST | `/lapangan` | List / create fields | JWT |
| GET / PUT / DELETE | `/lapangan/:id` | Get / update / delete a field | JWT |
| POST / PATCH / DELETE | `/lapangan/bulk` | Bulk create / update / delete fields | JWT |
| GET / POST | `/booking` | List / create bookings | – |
| GET / PUT / DELETE | `/booking/:id` | Get / update / delete a booking | – |

Bulk request example:

```json
POST /lapangan/bulk
{ "data": [ { "name": "Field A", "type": "mini", "price": 150000, "address": "Jakarta" } ] }
```

## Getting Started

```bash
npm install
cp .env.example .env   # then fill in your values
npm run dev
```

Server runs on `http://localhost:3000`.

## Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Server port (default `3000`) |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` | PostgreSQL connection |
| `DB_LOGGING` | Log SQL queries (`true` / `false`) |
| `SECRET_KEY` | JWT signing secret |
| `SALT_ROUNDS` | bcrypt salt rounds |

## Project Structure

```
src/
├── entity/       # TypeORM entity schemas
├── repository/   # database access logic
├── routes/       # Express routers
├── validators/   # express-validator rules
├── utils/        # JWT & password helpers
├── data-source.js
└── index.js
```
