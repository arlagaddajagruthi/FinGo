# FinGo

A personal finance tracker for accounts, transactions and budgets.

## Features
- Account and transaction management with a dashboard
- Budgets with email messages
- Receipt scanning with Gemini

## Stack
Next.js, React, Prisma, Clerk, Arcjet, Inngest, Resend, Tailwind CSS

## Run locally
```bash
npm install
# add your database, Clerk, Gemini, Arcjet and Resend keys to .env
npx prisma migrate dev
npm run dev
```
