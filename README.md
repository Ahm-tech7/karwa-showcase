# Karwa: Airport Transfer Booking and Operations System

A bilingual (Arabic and English) booking website and operations dashboard for Karwah Al Matar, an airport transfer company serving Jeddah, Makkah and Madinah. Customers book online, and staff run trips, captains, fleet, customers and accounting from one dashboard. It shares its platform with my Alnukhbah project, with its own design and features for Karwa.

> The source code is private and there is no public link yet. This page describes the project; code can be shown to interviewers on request. Every customer, trip and amount in the dashboard screenshots is made up.

## What it does

**For customers**
- Online booking in Arabic or English: one way, round trip, by the hour or multi-city
- A booking page and a trip tracking link for each booking
- Customer accounts, a fleet page and day and night looks

**For staff**
- A live operations centre: today's trips, trips without a captain, unpaid trips, income and profit
- Bookings, customers, partner companies and vendors
- Captains and fleet: vehicles, documents, handovers, costs and a live map
- Double-entry accounting: journal, invoices, receipts, vouchers and VAT
- HR and payroll, documents and contracts, reports and smart alerts
- Roles and permissions, and an audit trail

**Separate sign-ins** for customers, companies, vendors, captains and staff

**Quality**
- An automatic check suite covers booking, money, security and permissions, using an empty test database in memory
- Every change pushed to the main branch deploys automatically

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS |
| Backend and database | Supabase (PostgreSQL, Auth, row-level security) |
| Hosting and deploys | Hostinger, GitHub Actions |
| Monitoring | Sentry |
| Other | Chart.js, MapLibre GL, Web Push, QR codes, an Android app wrapper |

## My role

I adapted the platform for Karwa, set up its database, hosting and automatic deploys, and I am developing it with AI coding tools.

## Screenshots

**Home page (English)**

![Home page in English](screenshots/home-en.png)

**Home page (Arabic)**

![Home page in Arabic](screenshots/home-ar.png)

**Fleet page**

![Fleet page](screenshots/fleet-en.png)

**Operations centre**

![Operations centre](screenshots/dashboard.png)

**Daily operations**

![Daily operations](screenshots/operations.png)

**Customers dashboard**

![Customers dashboard](screenshots/customers.png)

**Staff sign-in**

![Staff sign-in](screenshots/staff-login.png)

**On a phone**

<img src="screenshots/phone.png" alt="Home page on a phone" width="320">
