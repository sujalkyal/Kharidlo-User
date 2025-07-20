# Kharidlo User – E-Commerce Web App

Kharidlo User is a full-featured e-commerce platform built with Next.js, Prisma, and PostgreSQL. It provides a modern shopping experience with authentication, product catalog, cart, checkout, wishlist, and user account management.

## Features

- User authentication (Google OAuth, custom login/signup)
- Product catalog with categories and search
- Product details, reviews, and ratings
- Cart and checkout flow
- Wishlist management
- Order history and account dashboard
- Responsive UI with TailwindCSS and DaisyUI
- PDF export for orders (jsPDF)
- Toast notifications (react-toastify)

## Tech Stack

- **Frontend**: Next.js (App Router), React 19
- **Backend**: Next.js API routes, Prisma ORM
- **Database**: PostgreSQL
- **Authentication**: next-auth
- **Styling/UI**: TailwindCSS, DaisyUI
- **Other**: Recharts, jsPDF, react-toastify

## Live Demo

Access the live app here: [https://ecomm-user-app.vercel.app/](https://ecomm-user-app.vercel.app/)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/sujalkyal/Kharidlo-User.git
cd Kharidlo-User
```

### 2. Install dependencies

```bash
npm install
# or
yarn install
```

### 3. Configure environment variables

Create a `.env` file in the project root (you can copy from `.env.example`) and provide the following values:

```env
GOOGLE_CLIENT_ID=your-google-client-id            # Google OAuth client ID
GOOGLE_CLIENT_SECRET=your-google-client-secret    # Google OAuth client secret
NEXT_PUBLIC_BACKEND_URL=http://localhost:3000     # Backend API base URL (use your deployed URL in production)
NEXTAUTH_SECRET=your-nextauth-secret              # NextAuth secret (generate a secure random string)
NEXTAUTH_URL=http://localhost:3000                # Auth callback URL (use your deployed URL in production)
DATABASE_URL=your-database-url                    # PostgreSQL connection string
# Example: postgresql://user:password@host:port/database?sslmode=require
```

> **Note:**
> - For production, set `NEXT_PUBLIC_BACKEND_URL` and `NEXTAUTH_URL` to your deployed domain, e.g. `https://ecomm-user-app.vercel.app/`.
> - Keep your secrets safe and never commit `.env` files to version control.

### 4. Set up the database

Run Prisma migrations and generate client:

```bash
npx prisma migrate dev --schema=./db/prisma/schema.prisma
npx prisma generate --schema=./db/prisma/schema.prisma
```

### 5. Start the development server

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

- `dev`: Start development server
- `build`: Build for production (includes Prisma client generation)
- `start`: Start production server
- `lint`: Run linter

## Folder Structure

- `app/` – Next.js app router pages and API routes
  - `api/` – RESTful endpoints (auth, product, user, cart, etc.)
  - `dashboard/`, `account/`, `cart/`, `wishlist/`, etc. – UI pages
- `components/` – Reusable React components
- `db/` – Prisma schema and migrations
- `public/` – Static assets
- `lib/` – Utility libraries (e.g., auth helpers)

## Deployment

You can deploy on [Vercel](https://vercel.com/) or any platform supporting Next.js and PostgreSQL. See [Next.js deployment docs](https://nextjs.org/docs/app/building-your-application/deploying).

## License

MIT
