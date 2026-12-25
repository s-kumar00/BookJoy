# 📚 BookJoy

An online bookstore learning project with a React storefront and a book-management dashboard.

![React](https://img.shields.io/badge/React-18-61DAFB) ![Express](https://img.shields.io/badge/Express-API-000000) ![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248)

## Features

- 3D coverflow book carousel on the home page
- Shop with category filtering and "Load More"
- Book cards with favourite toggle and quantity selector
- Sign up, log in and password reset by emailed code
- Dashboard to add, edit and delete books

**Tech:** React, Vite, Tailwind CSS, Flowbite, Swiper, Node.js, Express, MongoDB, JWT, Nodemailer

## Run locally

Needs Node.js, MongoDB and an SMTP account (port 465). Create `Book_Backend/.env` with
`DB_CONNECT`, `JWT_SECRET`, `HOST`, `USER`, `PASS` and optionally `PORT`.

```bash
cd Book_Backend && npm install && npm run dev
cd book_fronted && npm install && npm start   # second terminal
```

- On macOS/Linux `USER` is already set: use `USER=you@example.com npm run dev`.
- For local login, change the API address in `book_fronted/src/api/axiosInstance.js`.

## Status

Work in progress and not production-ready.

- Cart, About, Blog and dashboard overview are placeholders.

Built by [Sikandar Kumar](https://github.com/s-kumar00).
