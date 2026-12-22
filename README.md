# BDDPA: Backend API

REST API for the Bhola District Dental Practitioners Association website.

**Live site:** [bddpa.pro.bd](https://bddpa.pro.bd) · **Frontend:** [frontend](https://github.com/tahmidhabib2002/frontend)

## Features

- Member registration, directory, public profiles and verification lookup
- Role-based admin access (Super Admin, Admin, Editor)
- Notices, news, events, gallery and home page content
- Contact messages, email broadcast, activity log and CSV export
- Rate limiting and input validation

## Built with

Node.js, Express, MongoDB (Mongoose), JWT, Cloudinary and Nodemailer. Deployed on Vercel.

## Run locally

```bash
npm install
npm run dev
```

Create a `.env` file first. Never commit it.

| Variables | Purpose |
| --- | --- |
| `MONGODB_URI` | Database connection |
| `JWT_SECRET`, `JWT_EXPIRE`, `COOKIE_EXPIRE` | Login sessions |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Image uploads |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM` | Outgoing email |
| `FRONTEND_URL`, `PUBLIC_SITE_URL`, `PORT` | Site addresses and port |

## Structure

| Path | Contents |
| --- | --- |
| `server.js` | App entry point |
| `routes/`, `controllers/` | Endpoints and their logic |
| `models/` | Database models |
| `middlewares/` | Authentication, validation, rate limits and errors |
| `config/`, `helpers/` | Services and email templates |

Built and maintained by [Tahmid Habib](https://github.com/tahmidhabib2002).
