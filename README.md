<div align="center">

# Hi, I'm Sylvio Lima 👋
### Software Engineer · Florida, USA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sylviolima-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sylviolima)
[![Email](https://img.shields.io/badge/Email-dmsylvio@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:dmsylvio@gmail.com)
[![Location](https://img.shields.io/badge/Zephyrhills,_FL-USA-lightgrey?style=flat&logo=googlemaps&logoColor=white)](#)

</div>

---

## About me

I move systems that are already in use off legacy platforms, and compare the result with the original before the switch. So far: a national internship platform with 1M+ records and a news site with 54,442 articles and 44,210 files.

How I do it, and why:

- **Dry run first**, so errors show up in a report and not in production
- **Imports that can run again**, so a failed run doesn't leave duplicates behind
- **The old system stays available** until the numbers match, so there is a way back
- **A final comparison with the original**, so I can show what matched and what didn't

---

## Migrations

*Client repositories are private; the links go to the live products.*

### [Brasília Estágios](https://brasiliaestagios.com.br)

National internship platform in Brazil. It connects students, companies and schools, and handles the internship contracts. The first system was hand-written PHP and MySQL, with no foreign keys and no indexes. I moved it to Yii2 first, then to Next.js and PostgreSQL.

**Strategy, and why**

- Data fixed in the old database first, by rules and with a backup of every changed row, so the old system improved right away and the import became almost a straight copy
- Checks before the import: a broken reference, a missing value or a duplicate stops it, so bad data doesn't reach the new database
- Import in a single transaction: it loads everything or nothing
- Old passwords kept and converted at the first login, so people didn't have to create a new one

**Results**

- 1M+ records cleaned, deduplicated and migrated across the stages
- Full test before the switch: 467,774 rows in about 30 seconds, same count in all 23 tables, and 400 records compared field by field with 0 differences
- 214,353 accounts imported
- 60 foreign keys and 68 indexes; searches went from minutes to milliseconds

`Next.js` · `TypeScript` · `tRPC` · `Drizzle ORM` · `PostgreSQL` · `Better Auth` · `Zod` · `React Native (Expo)`, with the mobile app in development

### [Capital do Pantanal](https://www.capitaldopantanal.com.br)

Regional news site in Brazil with 55,000+ articles and 220,000+ monthly visits. It had already gone from WordPress to a vendor's CMS. Now it runs on Next.js and PostgreSQL, and the newspaper no longer depends on that vendor.

**Strategy, and why**

- Every row validated in a dry run, so errors showed up in a report and not on the site
- Import with the old IDs, so each run updates instead of duplicating
- Only the 126 new articles and 76 new files came in before the switch, so the newsroom kept publishing until the last day
- Files moved to S3 storage in 4 steps: list, download with retry and resume, verify (size, real type, SHA-256) and upload
- Old image addresses redirect (301) to the new ones, so old links keep working

**Results**

- 54,442 articles compared with the original: 0 differences in title, address, date, section, tags and cover image
- 1,016 pages audited for SEO: 0 divergences
- 44,210 files moved; a 1.7 MB image is now 14 KB in lists

`Next.js` · `TypeScript` · `tRPC` · `Drizzle ORM` · `PostgreSQL` · `S3 (Garage)` · `Docker` · `Coolify` · `Oracle Cloud` · `Cloudflare`

---

## Other projects

### [Toppi Açaí Bowl](https://toppiacai.com)

Online store plus iOS and Android apps for an açaí shop in Peabody, Massachusetts, on the Square API. Live on the [App Store](https://apps.apple.com/us/app/id6823392814) and [Google Play](https://play.google.com/store/apps/details?id=com.toppiacai.app).

- Menu and prices come only from Square, so the shop changes a price once and the site and the apps follow
- Square webhooks update the menu, and a job checks again every 15 minutes, because a webhook can get lost
- Cash orders need a phone confirmed by SMS, to stop fake orders
- From the first commit to the App Store in 38 days

`React Native (Expo)` · `Next.js` · `TypeScript` · `Drizzle ORM` · `PostgreSQL` · `Square` · `Twilio`

### Switch Hub

Billing, renewal and WordPress security platform for a web agency with about 140 client websites.

- Syncs sites and domains every day through the Hostinger API
- Creates Stripe invoices, sends reminders, suspends unpaid sites over SSH and puts them back online when Stripe confirms the payment
- Scans every WordPress install weekly for outdated versions and known vulnerabilities
- Job queue with retries, audit log, encrypted SSH keys and unit-tested billing rules

`Next.js` · `TypeScript` · `tRPC` · `Drizzle ORM` · `PostgreSQL` · `pg-boss` · `Stripe` · `Resend`

### [Every Party Decor](https://everypartydecor.com)

Rental management for a party company in Everett, Massachusetts, replacing a legacy PHP/MySQL system.

- Stock control by rental date, so the same item isn't booked twice; only confirmed invoices reserve inventory
- Fastify REST API with public docs at [api.everypartydecor.com/docs](https://api.everypartydecor.com/docs)
- Customers, items, estimates, invoices, payments, expenses and contracts, with PDF and email delivery

`Fastify` · `React` · `Vite` · `TypeScript` · `PostgreSQL` · `Drizzle ORM` · `Zod`

### [Orgaflow](https://orgaflow.dev)

Multi-tenant SaaS for small service companies: customers, estimates, invoices, payments, tasks and automations.

- Every request checks the active company and the user's membership, so one company can't see another's data
- Clients open an estimate through a link with a random token, so they approve or reject it without creating an account
- Events such as a paid invoice can create tasks automatically
- Stripe subscriptions, with plan limits checked on the server

`Next.js` · `React` · `tRPC` · `Drizzle ORM` · `PostgreSQL` · `Better Auth` · `Stripe` · `Vercel Blob` · `Resend` · `Zod`

---

## Experience

- **Switch Design Team** (Peabody, MA), Full-Stack Developer & Web Infrastructure, 2020 to present. 140+ client websites, with a median response time of 0.3 seconds across the 41 portfolio sites (December 2026).
- **INMET**, Brazil's national weather service, Full-Stack Developer, 2017 to 2019. AdonisJS APIs behind the new portal (PrevMet and apitempo), a plugin that stores the system logs, LDAP single sign-on and PHP to Yii2 migration. One of the sites, tempo.inmet.gov.br, later reached 5.2 million users in 12 months.
- **Boa Imagem** (Brasília, Brazil), Full-Stack Developer, 2015 to 2017. PHP applications, plus payment, CRM and email marketing integrations for agency clients.

---

## Tech stack

**Languages:** `TypeScript` · `JavaScript` · `PHP` · `SQL`

**Frontend and mobile:** `React` · `Next.js` · `React Native` · `Expo` · `Tailwind CSS` · `Zod`

**Backend:** `Node.js` · `tRPC` · `Fastify` · `AdonisJS` · `Express.js` · `Yii2`

**Databases:** `PostgreSQL` · `MySQL` · `Drizzle ORM`

**Infrastructure:** `Linux` · `Docker` · `Coolify` · `Oracle Cloud` · `Cloudflare` · `S3 storage` · `DNS` · `SSL`

**Auth and payments:** `Better Auth` · `LDAP/SSO` · `Stripe` · `Square`

**Tools:** `Git` · `Biome` · `pnpm`

---

## Training

- Springboard Software Development Career Program (Amazon Career Choice), completed in June 2026
- AWS training courses: Cloud Practitioner Essentials (2026) and EC2 for Windows Instances: Troubleshooting (2025)

---

<div align="center">

*"Ship things. Document them. Make them work."*

</div>
