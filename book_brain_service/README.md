# Book Brain Service

Core REST API for Book Brain. This service owns the application business logic for book discovery, chapter reading, authentication, personal reading features and rankings.

## Technology

Node.js 18 (Docker image), Express, PostgreSQL (`pg`), JWT, bcrypt, Joi, Nodemailer and Winston. A MySQL adapter exists, but current queries and migrations use PostgreSQL-specific syntax; PostgreSQL is the recommended database.

## Structure

```text
book_brain_service/
├── server.js
├── src/
│   ├── app.js
│   ├── configs/             # Database and migrations
│   ├── controllers/         # HTTP request handling
│   ├── middleware/          # Authentication and rate limiting
│   ├── routes/              # REST routes
│   ├── services/            # Business logic and database queries
│   ├── models/
│   └── utils/               # Validation, logging and response helper
├── database/                # SQL resources
├── test/                    # Guest and visibility contract tests
└── Dockerfile
```

## Local setup

```bash
cp .env.example .env
npm install
npm run dev
```

Run from this directory. Fill `.env` before starting. Default port: `3000`. Use `npm start` for normal execution and `npm test` for the Node test suite.

| Variable | Description |
|---|---|
| `PORT`, `NODE_ENV` | Runtime configuration |
| `DB_TYPE` | Set to `postgres` |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Database connection |
| `JWT_SECRET` | Secret shared with recommendation service |
| `FRONTEND_URL` | Frontend URL used by account flows |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS` | SMTP configuration |
| `PUBLIC_RATE_LIMIT_WINDOW_MS`, `PUBLIC_RATE_LIMIT_MAX` | Public request rate limit |
| `AUTH_RATE_LIMIT_WINDOW_MS`, `AUTH_RATE_LIMIT_MAX` | Authentication rate limit |

The existing application database is a prerequisite. Review the SQL files and migrations before applying them; `database/ddl.sql` alone is not a complete verified bootstrap. The visibility migration adds `books.is_visible` with a default of `FALSE` and updates ranking views. The notes migration creates `book_notes` and indexes. Only approve books for publication after confirming their eligibility; chapters inherit the parent book's visibility.

## API reference

All paths below are relative to `/api/v1`. Public routes support guest access; protected routes require `Authorization: Bearer <token>`.

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/books` | Public | List/filter books (`page`, `limit`, `category_id`, `author_id`, `status`) |
| GET | `/books/search` | Public | Search (`keyword`, `limit`) |
| GET | `/books/trending` | Public | Trending books (`limit`) |
| GET | `/books/chapters` | Public | Chapter list (`bookId`) |
| GET | `/detailBook` | Public | Book detail or chapter content (`id`, optional `chapter`) |
| GET | `/rankings/books` | Public | Book rankings |
| GET | `/rankings/authors` | Public | Author rankings |
| GET | `/books_reviews` | Public | Read book reviews |
| GET | `/reviews/stats` | Public | Review statistics |
| POST | `/auth/register` | Public | Register |
| POST | `/auth/login` | Public | Sign in |
| POST | `/auth/forgot_password` | Public | Request password reset |
| POST | `/auth/reset_password` | JWT | Reset password |
| POST | `/auth/change_password` | JWT | Change password |
| POST | `/auth/update` | JWT | Update account |
| POST | `/auth/delete` | JWT | Delete account |
| GET | `/categories` | JWT | Categories |
| GET / POST | `/favorites` | JWT | List / toggle favorites |
| GET / POST | `/subscriptions` | JWT | List / toggle book subscriptions |
| GET / POST | `/reading_history` | JWT | Read / update reading history |
| GET / POST | `/book_notes` | JWT | List / create notes |
| POST | `/book_notes/delete` | JWT | Delete note |
| POST | `/reviews` | JWT | Add review |
| POST | `/reviews/delete` | JWT | Delete review |
| GET / POST | `/notifications` | JWT | List / handle notifications |

For request bodies and validation rules, consult `src/routes/`, `src/controllers/` and `src/utils/`. Existing route names and casing are intentional for client compatibility.

```bash
curl 'http://localhost:3000/api/v1/books?page=1&limit=10'
curl 'http://localhost:3000/api/v1/books/search?keyword=history'
curl 'http://localhost:3000/api/v1/detailBook?id=1&chapter=1'
curl -H "Authorization: Bearer $TOKEN" http://localhost:3000/api/v1/favorites
```

Example success envelope (illustrative):

```json
{"code":200,"data":[],"status":"success","message":"Operation completed","error":""}
```

## Authentication and safeguards

`optionalAuth` allows guest access and falls back to guest mode for invalid or expired tokens. `requireAuth` verifies JWT and checks the account against the database. Public content and authentication endpoints use separate in-memory, IP-based rate limits (600 and 20 requests per minute by default). Limits are process-local, not distributed. The service trusts one proxy hop; keep it behind a controlled gateway. Browser CORS configuration is defined in `src/app.js`.

## Docker

From the repository root:

```bash
docker build -t book-brain-service:local ./book_brain_service
```

For deployment through the published image, use the [root README](../README.md). See [build.md](build.md) for existing image publishing instructions.

## Tests

```bash
npm test
```

The repository contains `guest-contract.test.js` and `visibility-contract.test.js`. These tests are not a substitute for integration testing against a real database and gateway.
