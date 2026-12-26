# HisabBook – Sales, Purchase & Customer Management

A mobile-first full-stack billing and inventory app.
- Frontend: React + Vite + Tailwind CSS
- Backend: Node.js + Express
- Database: MongoDB Atlas (Mongoose)
- Features: customer profiles, sales invoices, purchase invoices, product stock, payment/due tracking, dashboard and date-filtered reports.

## Setup

### 1. Requirements
Node.js 18+, npm, and a MongoDB Atlas database.

### 2. Backend
```bash
cd server
cp .env.example .env
# Add your MongoDB Atlas connection string in MONGO_URI
npm install
npm run dev
```
Backend runs at http://localhost:5000

### 3. Frontend
Open another terminal:
```bash
cd client
npm install
npm run dev
```
Frontend runs at http://localhost:5173

The Vite dev server proxies `/api` requests to the backend.

## Notes
- Create products before making sales or purchases.
- Purchases increase stock; sales decrease stock.
- Customer balances are updated from sales invoices and payments.
- Reports use invoice dates and support daily, monthly, yearly, and custom date ranges.
- This starter includes no authentication. Add authentication and role permissions before exposing it publicly.
- For production, deploy the API and frontend, set secure environment variables, configure CORS, backups, HTTPS, and database access restrictions.
