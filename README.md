# AutoFlow — Vehicle Maintenance Tracker

A full stack MERN platform for tracking vehicle maintenance, fuel, expenses and service bookings, with separate dashboards for customers, owners, managers and admins.

**Live:** https://auto-flow-810.pages.dev

## Features
- **Vehicles:** add and manage vehicles, view per-vehicle details and history
- **Maintenance and upcoming services:** log service records and track what is due next
- **Fuel and expenses:** fuel consumption logs, expense reports and performance analytics with charts
- **Service centers:** browse centers and book service; a garage console for the people running them
- **Complaints:** customers raise complaints and admins resolve them
- **Notifications:** in-app notifications and email (password reset, alerts)
- **Payments:** Stripe checkout for paid services
- **Role-based access:** `customer`, `owner`, `manager` and `admin`, enforced with JWT auth middleware
- **Admin tools:** user management, store management and complaint resolution
- **Light and dark theme**, responsive layout

## Stack
| Layer | Tech |
|---|---|
| Frontend | React 19, Vite, Redux Toolkit, TanStack Query, React Router, Formik + Yup, Recharts, Bootstrap, Framer Motion |
| Backend | Node.js, Express, Mongoose (MongoDB), JWT, bcryptjs, Helmet, express-rate-limit, Multer |
| Services | Stripe (payments), Supabase and Cloudinary (file storage), Nodemailer (email) |

## Project structure
```
backend/    Express API (routes, controllers, models, middleware)
frontend/   React app (pages, components, store)
```
The API is mounted at `/api/v1` and rate limited under `/api`.

## Run locally
Requires Node.js 20+ and a MongoDB database.

```bash
npm run install-all
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
# fill in the values in both .env files
npm run dev
```
This starts the API and the Vite dev server together.

### Environment variables
Backend (`backend/.env`): `PORT`, `CLIENT_URL`, `FRONTEND_URL`, `MONGODB_URI`, `JWT_SECRET`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `SUPABASE_URL`, `SUPABASE_KEY`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_FROM`.
Frontend (`frontend/.env`): `VITE_API_BASE_URL`.

Use Stripe **test** keys while developing. Never commit `.env` files.

## Build
```bash
npm run build
```

## Contact
Fisal Khan · fisalkhan.dev@gmail.com · https://www.linkedin.com/in/fisalkhan/
