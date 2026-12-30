# RentWise

> How I built RentWise, a site for renting flats in Bangalore that shows the usual rent beside every flat. Next.js on Cloudflare Workers with Supabase Postgres.

Flats for rent in Bangalore, with the usual rent beside each one. You see what similar flats in the same area go for before you call the owner.

[Open RentWise](https://rentwise.devshipit.com) [Source on GitHub](https://github.com/devag7/rentwise)

- **Role**: Design and development, solo
- **Built**: March 2026 to now, redesigned in December
- **Status**: Live at [rentwise.devshipit.com](https://rentwise.devshipit.com)
- **Price**: Free for renters and owners
- **Stack**: Next.js 16, TypeScript, Cloudflare Workers, Supabase (Postgres, Auth, Storage), MapLibre, Resend
- **License**: MIT

![RentWise home page with a flat search and a To Let board showing the usual rent for a 2BHK in Hebbal](https://devshipit.com/assets/img/rentwise-home.webp)

The home page on 30 December 2026.

![RentWise rent by area page with the median rent for each flat size and the cheapest and most expensive areas for a 2BHK](https://devshipit.com/assets/img/rentwise-areas.webp)

Rent by area, from 797 live listings on 30 December 2026.

## The problem

Half of the 2BHK flats to let in Bangalore ask between ₹20,000 and ₹40,000 a month (RentWise, 30 December 2026). A listing doesn't tell you where in that range it should sit.

## What I built

- **The usual rent on every flat.** Each flat is compared with others of the same size in the same area that are to let now. With fewer than three to compare, it says so and gives no verdict.
- **[Check a rent](https://rentwise.devshipit.com/check).** Type "2BHK HSR 42k" and you get the usual rent there, plus cheaper flats nearby.
- **[Rent by area](https://rentwise.devshipit.com/bangalore/rent).** A page for each area and flat size with the median rent and the usual range.
- **[What do you pay?](https://rentwise.devshipit.com/my-rent)** Renters add their own rent without an account. Their figures appear only once five people in the same group have answered.
- **Owners list free.** A new listing waits for approval before it goes live, tenants write to the owner directly, and there is no brokerage.
- **Email alerts** for an area, with one-click unsubscribe.

## How it runs

The site is a Next.js app on Cloudflare Workers. Supabase holds the database, sign-in and photos, and the medians are worked out in SQL so every page shows the same figure. Scheduled jobs keep listings fresh and take down flats that are gone.

## If you run a property agency

This is the closest thing I can show you to your own site: search by area, size and rent, a page for every area that Google can index, owners adding their own flats, an approval queue and email alerts. [Here is how a project with me works](https://devshipit.com/services/).

---

Canonical page: https://devshipit.com/work/rentwise/  
Site guide for agents: https://devshipit.com/llms.txt  
Contact: hello@devshipit.com
