# Food Delivery App

A full stack food ordering app built with the MERN stack. Customers browse the menu, add dishes to a cart and pay with Stripe. An admin panel lets the owner add dishes and follow orders.

**Live site:** https://food-delivery-frontend-aeb7.onrender.com

## Features

**Customer app (`frontend`)**
- Browse the menu by category and add or remove dishes from the cart
- Sign up and log in, with the cart saved to your account
- Place an order with a delivery address and pay through Stripe Checkout
- Payment verification page and a My Orders page with order status

**Admin panel (`admin`)**
- Add a dish with an image, name, price and category
- List and remove dishes
- See all orders and update their status

**Backend (`backend`)**
- REST API: `/api/food`, `/api/user`, `/api/cart` and `/api/order`
- JWT authentication and bcrypt password hashing
- Image uploads with Multer, served from `/images`
- Stripe Checkout sessions for payments

## Tech stack

| Part | Built with |
| --- | --- |
| Frontend and admin | React, Vite, React Router, Axios |
| Backend | Node.js, Express, MongoDB, Mongoose, JWT, bcrypt, Multer, Stripe |

## Project structure

```
Food-Delivery-App/
├── frontend/   # customer app
├── admin/      # admin panel
└── backend/    # Express API
```

## Running it locally

```bash
cd backend && npm install && npm run server   # port 4000 by default
cd frontend && npm install && npm run dev
cd admin && npm install && npm run dev
```

Create `backend/.env` with:

```
PORT=4000
JWT_SECRET=
STRIPE_SECRET_KEY=
```

The MongoDB connection string is currently set in `backend/config/db.js`. Moving it into `.env` keeps it out of the code.
