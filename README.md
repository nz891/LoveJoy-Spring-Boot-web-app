# Lovejoy: Secure Web Application

Most login pages are a single form. This one is a chain of defences: verify your email, pass
the CAPTCHA, survive the lockout counter, then prove it's really you with a one-time code.

Lovejoy is a Spring Boot app where users submit a photo and description of an item for
evaluation, and admins review the requests. The business side is deliberately simple: the
focus is on building authentication and web-security defences properly.

**[Live demo](https://lovejoy-spring-boot-web-app-production.up.railway.app)** · free hosting, so it may take up to a minute to wake up.
*Email sending is still being set up on the live version, so registration currently works only when running locally.*

---

## Security features

| Area | What it does |
|---|---|
| **Passwords** | Hashed with BCrypt; must be 8+ characters with a digit and a symbol |
| **Email verification** | Accounts stay disabled until a one-day verification link is clicked |
| **Two-factor login** | 6-digit code from `SecureRandom`, emailed, valid 5 minutes, single use |
| **Brute-force protection** | Account locks for 15 minutes after 3 failed logins |
| **Bot protection** | Google reCAPTCHA checked before the account is even looked up |
| **Password reset** | Security question (answer stored as a BCrypt hash), then a reset link valid 2 hours |
| **Access control** | `ROLE_USER` and `ROLE_ADMIN`; `/admin/**` restricted to admins |
| **CSRF** | Spring Security tokens on every form |
| **XSS** | User descriptions HTML-escaped before storage |
| **File uploads** | PNG/JPEG only, max 5 MB, renamed to random UUIDs |

## User flow

```
Register → Verify email → Log in (password + CAPTCHA) → Enter 2FA code
                                                          ├── User  → Evaluation form
                                                          └── Admin → Request dashboard
```

## Project structure

```
controller/   Auth, TwoFactor, Evaluation, Admin, Home
service/      UserService, TwoFactorAuthService, RecaptchaService,
              FileStorageService, EmailService, CustomUserDetailsService
security/     SecurityConfig, LoginSuccess (starts 2FA), LoginFailed (lockout)
model/        User, Role, EvaluationRequest, PasswordResetToken
repository/   Spring Data JPA repositories
```

## Tech stack

Java 17 · Spring Boot · Spring Security · Spring Data JPA · Thymeleaf · MySQL ·
Google reCAPTCHA · MailHog (local email) · Docker · Railway (hosting)

##  Running locally

**You'll need:** Java 17+, MySQL and Docker.

1. Clone the repo and create the database:
   ```
   git clone https://github.com/nz891/LoveJoy-Spring-Boot-web-app.git
   cd LoveJoy-Spring-Boot-web-app
   ```
   ```sql
   CREATE DATABASE lovejoy_db;
   ```
2. Start MailHog, which catches the app's emails:
   ```
   docker run -d -p 1025:1025 -p 8025:8025 mailhog/mailhog
   ```
3. Get reCAPTCHA keys at google.com/recaptcha/admin (v2 checkbox, domain `localhost`).
4. Set your settings and run:
   ```
   export DB_PASSWORD='your-mysql-password'
   export DDL_AUTO=update
   export RECAPTCHA_SITE_KEY='your-site-key'
   export RECAPTCHA_SECRET='your-secret-key'
   ./mvnw spring-boot:run
   ```
5. Open **http://localhost:8080** for the app and **http://localhost:8025** to see
   verification links and 2FA codes.

Demo accounts are created on first start by `DataInitializer` (local use only).

## Known limitations

Built for a university computer security module. Reviewing my own code afterwards turned up
these gaps, which are next on the list to fix:

- **2FA can be skipped:** after the password step, protected pages are reachable without the
  code. Fix: grant a temporary pre-2FA role and give the real roles only after verification.
- **The upload check can be fooled:** it trusts the browser's content type and keeps the original
  extension. Fix: decide the extension from the verified file type.
- **No limits on guessing:** security answers and 2FA codes can be retried without limit, and
  the forgot-password page reveals whether an email is registered.
