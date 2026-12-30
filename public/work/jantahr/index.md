# JantaHR

> How I built JantaHR, open-source HR and payroll software for Indian companies: PF, ESI, TDS, professional tax and LWF every month, from free to ₹119 a seat.

Open-source HR and payroll for Indian companies. It works out provident fund (PF), ESI, professional tax, labour welfare fund (LWF) and TDS every month, and prepares the files a company uploads to the EPFO, ESIC and its bank.

[Open JantaHR](https://jantahr.devshipit.com) [Pricing](https://jantahr.devshipit.com/pricing) [Source on GitHub](https://github.com/devag7/jantahr)

- **Role**: Design and development, solo
- **Built**: September 2026 to now
- **Status**: Live at [jantahr.devshipit.com](https://jantahr.devshipit.com)
- **Price**: Free, or from ₹49 per employee a month
- **Stack**: NestJS, Prisma, PostgreSQL, Next.js, Supabase, Vercel, Razorpay, Expo
- **License**: AGPL-3.0

![A JantaHR payroll run for November 2026 with gross pay, deductions, net pay and employer contributions](https://devshipit.com/assets/img/jantahr-payroll.webp)

A payroll run. Every column is worked out from attendance and the statutory rules. The people are sample data.

![JantaHR compliance calendar listing salary, TDS, EPF, ESI and return deadlines with their status](https://devshipit.com/assets/img/jantahr-compliance.webp)

The compliance calendar, with a button to mark each item filed.

![JantaHR employee home screen on a phone with shortcuts for leave, attendance and payslips](https://devshipit.com/assets/img/jantahr-mobile.webp)

What an employee sees on a phone.

## The problem

Indian payroll is mostly rules, and they keep moving. The provident fund wage ceiling changed in the middle of September 2026. ESI runs in contribution periods, professional tax differs by state, and income tax has two regimes. Small companies either pay per employee for software or keep it all in a spreadsheet.

## What I built

- **Payroll engine.** Salary structures with formulas, part-month pay for people who join mid-month, loss of pay from attendance, arrears and loans. Every statutory rule links to the notification it comes from.
- **Files ready to upload.** The monthly EPF return (ECR) and the ESI file for their portals, professional tax and LWF registers, a payment list for the bank and a quarterly TDS extract, with a compliance calendar that shows each due date.
- **The rest of HR.** Leave, attendance with a location check, onboarding, exits with full and final settlement, appraisals, recruitment, expenses and a helpdesk.
- **An Android app for employees** to check in, apply for leave and open payslips. It is in closed testing on Google Play, so it is not public yet.
- **Privacy and security.** Two-factor sign-in, field-level encryption for PAN, Aadhaar and bank details, row-level security, and tools for the DPDP Act.
- **Billing.** Per-seat plans on Razorpay subscriptions, with invoices and a 14-day trial that needs no card.

## Free tools, no sign-up

These run on the payroll engine's own rules, and tests check that they give the same answer as a payroll run: the [PF and ESI calculator](https://jantahr.devshipit.com/pf-calculator), [in-hand salary calculator](https://jantahr.devshipit.com/salary-calculator), [HRA calculator](https://jantahr.devshipit.com/hra-calculator), [gratuity calculator](https://jantahr.devshipit.com/gratuity-calculator) and [salary slip generator](https://jantahr.devshipit.com/salary-slip-format).

## How it runs

The web app and API deploy as one Vercel project in Mumbai, on Supabase for the database, files and scheduled jobs. A company that wants its data on its own server can self-host the whole product, with no employee limit and no licence fee.

## What it costs

Free for up to 20 employees, with payroll included for up to 10. Standard is ₹59 per employee a month, or ₹49 billed yearly. Professional is ₹119, or ₹99 billed yearly. Paid plans start at 10 seats. The full table is on the [pricing page](https://devshipit.com/pricing/).

---

Canonical page: https://devshipit.com/work/jantahr/  
Site guide for agents: https://devshipit.com/llms.txt  
Contact: hello@devshipit.com
