# Node.js TypeScript MySQL Boilerplate API

A fully functional authentication API built with Node.js, TypeScript, Express, Sequelize (MySQL), and JWTs.

## Features

- ✅ User Registration & Email Verification
- ✅ JWT Authentication + Refresh Token Rotation
- ✅ Role-Based Access Control (Admin / User)
- ✅ Forgot Password / Reset Password
- ✅ Full Account CRUD
- ✅ Swagger UI at `/api-docs`

## Project Structure

```
node-mysql-api/
├── _helpers/
│   ├── db.ts              # Sequelize + MySQL connection
│   ├── role.ts            # Role enum
│   ├── send-email.ts      # Nodemailer wrapper
│   └── swagger.ts         # Swagger UI router
├── _middleware/
│   ├── authorize.ts       # JWT auth + RBAC middleware
│   ├── error-handler.ts   # Global error handler
│   └── validate-request.ts # Joi validation helper
├── accounts/
│   ├── account.model.ts        # Sequelize Account model
│   ├── refresh-token.model.ts  # Sequelize RefreshToken model
│   ├── account.service.ts      # Business logic
│   └── accounts.controller.ts  # Express routes
├── config.json            # ⚠️  Edit this first!
├── swagger.yaml           # OpenAPI 3.0 spec
├── server.ts              # App entry point
├── tsconfig.json
└── package.json
```

## Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Configure `config.json`

Open `config.json` and update:

- `database.password` — your MySQL root password
- `secret` — a strong random string for JWT signing
- `smtpOptions` — get free test credentials at https://ethereal.email/

```json
{
  "database": {
    "host": "localhost",
    "port": 3306,
    "user": "root",
    "password": "YOUR_MYSQL_PASSWORD",
    "database": "node_mysql_api"
  },
  "secret": "SUPER_SECRET_KEY_REPLACE_ME_IN_PRODUCTION",
  "emailFrom": "info@my-node-api.com",
  "smtpOptions": {
    "host": "smtp.ethereal.email",
    "port": 587,
    "auth": {
      "user": "YOUR_ETHEREAL_USER",
      "pass": "YOUR_ETHEREAL_PASS"
    }
  }
}
```

> The database (`node_mysql_api`) will be **auto-created** on first run — no need to create it manually.

### 3. Run the server

```bash
# Development (auto-restarts on file changes)
npm run start:dev

# Production
npm start
```

The server starts on **http://localhost:4000**

### 4. Open Swagger UI

Visit **http://localhost:4000/api-docs** to explore and test all endpoints interactively.

---

## API Endpoints

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/accounts/register` | Public | Register new account |
| POST | `/accounts/verify-email` | Public | Verify email with token |
| POST | `/accounts/authenticate` | Public | Login, get JWT + refresh token |
| POST | `/accounts/refresh-token` | Cookie | Get new JWT using refresh token |
| POST | `/accounts/revoke-token` | JWT | Revoke a refresh token |
| POST | `/accounts/forgot-password` | Public | Send password reset email |
| POST | `/accounts/validate-reset-token` | Public | Validate reset token |
| POST | `/accounts/reset-password` | Public | Reset password |
| GET | `/accounts` | Admin | Get all accounts |
| GET | `/accounts/:id` | JWT | Get account by ID |
| POST | `/accounts` | Admin | Create account |
| PUT | `/accounts/:id` | JWT | Update account |
| DELETE | `/accounts/:id` | JWT | Delete account |

---

## Testing with Postman

1. **Register** → POST `/accounts/register`
2. Check Ethereal email inbox for verification token
3. **Verify** → POST `/accounts/verify-email` with `{ "token": "..." }`
4. **Login** → POST `/accounts/authenticate` — copy the `jwtToken` from response
5. **Use JWT** → Set `Authorization: Bearer <jwtToken>` on protected routes

---

## Security Notes

- JWT access tokens expire after **15 minutes**
- Refresh tokens expire after **7 days** and are stored in **HTTP-Only cookies**
- Refresh tokens are **rotated** on every use (old one is revoked)
- Passwords are hashed with **bcrypt** (10 rounds)
- Replace `config.json` secrets before deploying to production!
