# Pharmacy System: Offline Pharmacy Management Desktop App

> **Client project** · Built by **Abdul Rahman Rahimi** ([Rahimi Tech Solution](https://github.com/AbdulRahmanRahimi)) · The source code is private to the client.

A Windows desktop system for running a retail pharmacy in Afghanistan, with a full **Pashto** (right-to-left) interface. It covers sales at the counter, stock, customer credit, expenses and profit, and works completely offline on a single computer.

## Features

- **Point of sale** with barcode scanner support, for cash sales or credit sales on a customer's account
- **Medicines**: barcode, category, company, batch number, purchase and selling price, and expiry date
- **Inventory and stock entry**: stock received from suppliers, with low-stock and out-of-stock status
- **Customer loans**: each customer's credit sales, outstanding balance and partial payments
- **Expiry alerts**, colour-coded for medicines nearing or past their expiry date
- **Expenses** in six categories: rent, electricity, water, salaries, transport and other
- **Dashboard and reports**: daily, monthly and yearly sales, expenses and profit
- **Staff logins** with admin and cashier roles, and one-click database backup

## Engineering highlights

- **Fully offline, one installer.** The Electron app runs its own API server and an embedded SQLite database. There is no internet connection or database server to set up; the first launch creates the database and default accounts.
- **No overselling.** Each sale deducts stock inside a database transaction, and the whole sale is rejected if any item exceeds the stock available.
- **Balances are never stored.** A customer's balance is calculated from their credit sales minus their payments, so it cannot drift, and a payment can never exceed what is owed.
- **Secure sign-in.** Passwords are hashed with scrypt and a per-user salt, every API route requires a signed-in session, and user management is limited to admins.
- **Typed API contract.** An OpenAPI specification generates the frontend's data hooks and the server's validation schemas.

## Tech stack

| Layer | Tools |
|---|---|
| Desktop | Electron, Windows installer (electron-builder) |
| Frontend | React 19, Vite, Tailwind CSS 4, Radix UI, Recharts |
| Backend | Express 5, Drizzle ORM, Zod, OpenAPI |
| Database | SQLite (libSQL), embedded |

---

Designed and built by **Abdul Rahman Rahimi**.
