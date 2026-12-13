# Rapid Reach API

Express, MongoDB and Nodemailer back end for [Rapid Reach](https://github.com/Alrasheed-Adil/Rapid_Reach) ([live demo](https://rapid-reach-eight.vercel.app)).

## Endpoints

| Method | Path | What it does |
|---|---|---|
| POST | `/api/users/signup` | Create an account |
| POST | `/api/users/login` | Log in and receive a JWT |
| PUT | `/api/users/change-password` | Change password (auth) |
| POST | `/api/smtp/send` | Send one email through the user's SMTP server (auth) |
| POST | `/api/smtp/send-bulk` | Send to a list of recipients (auth) |
| DELETE | `/api/csv/clear` | Clear imported contacts (auth) |

## Tech stack

Node.js, Express, MongoDB with Mongoose, Nodemailer, Multer, JWT, bcrypt. Deployed on Vercel (`vercel.json`).

## Run locally

Create a `.env` file:

```
MONGO_URI=your-mongodb-connection-string
JWT_SECRET=any-long-random-string
PORT=5000
```

```bash
npm install
npm start
```
