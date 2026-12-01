# LeadDrive: Lead Management CRM for car dealers (demo)

**Live demo:** https://leaddrive-demo.pages.dev

**Designed & built by:** Debargha Chakraborty · [debargha.chakraborty01@gmail.com](mailto:debargha.chakraborty01@gmail.com)

A multi-tenant SaaS concept for Indian car dealerships. Leads from Facebook, Instagram, Google and the website land in one inbox. Each lead goes to the right salesperson within seconds, and WhatsApp follow-ups run on time until the car is delivered.

This demo has the full marketing website, the sign-up and payment flow, and a super-admin panel. All data is sample data stored in your browser, and payments are simulated.

> The source code is private. I'm happy to walk through it in an interview: write to me at [debargha.chakraborty01@gmail.com](mailto:debargha.chakraborty01@gmail.com).

![Home page](screenshots/01-home.png)

## Try it

| | |
|---|---|
| Website | https://leaddrive-demo.pages.dev |
| Admin panel | https://leaddrive-demo.pages.dev/admin/login |
| Admin login | `admin@leaddrive.in` / `Demo@123`, OTP `123456` |
| Hindi version | https://leaddrive-demo.pages.dev/hi |
| Tracking debug panel | add `?debug=1` to any page URL |

A suggested 5-minute tour:

1. **Pricing:** switch between monthly and yearly billing, drag the user slider and open the plan comparison.
2. **Buy a plan:** choose Growth, sign up, then pay at checkout with coupon `LAUNCH20` (simulated payment).
3. **Admin panel:** log in and find your new dealership under Tenants. Change a plan price and reload the pricing page.
4. **Campaign ROI:** spend, CPL, CAC, ROAS and the funnel for each campaign.
5. **Reset:** use "Reset demo data" in the admin sidebar.

## What's inside

**Public website (21 pages)**
- Home, features, integrations (Facebook/Instagram lead ads, webhook or polling), WhatsApp shared inbox, analytics and an industry page for car dealers
- Pricing with monthly and yearly billing, a user-count slider, plan comparison, add-ons and wallet rates
- Purchase flow: plan → account → checkout (gateway choice, coupons, GST invoice details) → workspace ready
- Blog, contact, demo booking, and legal pages (privacy, terms, data deletion)
- English and Hindi, including Hindi blog posts
- Cookie consent, plus a GA4 / Meta event layer with UTM and click-id attribution

**Super-admin panel (8 pages)**
- Dashboard: MRR trend, tenants, trials, locked accounts and sign-ups by source
- Plans and add-ons editor, which the pricing page uses straight away
- Tenants (trial, active, locked, cancelled), wallet rates and recharges
- Campaign ROI, website leads with attribution, and settings (payment gateways, GST, tracking IDs, SMS DLT, security, audit log)
- Email and password login with OTP two-step verification

## Built with

- HTML, CSS and vanilla JavaScript, with no framework and no build step
- A mock REST API layer (`api.js`) with simulated network delay, backed by `localStorage`, shaped like the planned Node.js API so the pages can switch to it later
- A design-token based component system, responsive from 360 px up
- Next step: a production version on **Next.js + NestJS + MySQL**

## Screenshots

| | |
|---|---|
| ![Pricing](screenshots/02-pricing.png) | ![Features](screenshots/03-features.png) |
| ![Integrations](screenshots/04-integrations.png) | ![WhatsApp inbox](screenshots/05-whatsapp.png) |
| ![Hindi home page](screenshots/06-home-hindi.png) | ![Admin dashboard](screenshots/07-admin-dashboard.png) |
| ![Admin tenants](screenshots/08-admin-tenants.png) | ![Campaign ROI](screenshots/09-admin-roi.png) |

---

© 2026 Debargha Chakraborty. LeadDrive is a placeholder brand name for this portfolio project. It is not a real company and does not take real payments.
