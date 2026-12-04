# Pothik: Bangladesh Tourism Information and Tour Planning Portal

![PHP](https://img.shields.io/badge/PHP-8-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-PDO-4479A1?logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white)

Pothik is a dynamic, database-driven tourism portal for Bangladesh. Visitors see a landing page; after registering and logging in, users can browse and search destinations, read and write reviews, plan trips, estimate trip costs and plan a budget. Administrators manage destination data through a protected admin panel.

Semester project for **CIS324 Web Engineering**, Daffodil International University (Fall 2026).

| | |
|---|---|
| **Live demo** | https://pothik-bd.infy.click/pothik/ |
| **API example** | https://pothik-bd.infy.click/pothik/api/destinations.php?q=cox&limit=5 |
| **Repository** | https://github.com/apupaul-ai/241-16-005_19_A_CIS324_Project |
| **Student** | Developed by <a href="https://github.com/apupaul-ai" target="_blank" rel="noopener noreferrer" class="underline hover:text-yellow-300">Apu Paul</a> (ID 241-16-005, Section 19-A) |

## Demo accounts

These are demo accounts with throw-away passwords, created only for evaluation.

| Role  | Email                    | Password   |
|-------|--------------------------|------------|
| Admin | `demo.admin@example.com` | `demo.admin@example.com` |
| User  | `demo.user@example.com`  | `demo1234` |

The admin account can open the Admin panel (add, edit, delete destinations). The user account cannot; opening an admin page returns `403 Forbidden`.

## Features

- **Landing page** with an auto-playing photo slideshow and animated text; guests must register or log in to use the rest of the site.
- **Authentication:** register, login, logout, with hashed passwords and login attempt limiting.
- **Destinations:** image cards, search by name, division or district, category filter, pagination, and a **live search** that calls the JSON API with `fetch()` (no page reload).
- **Destination details** with user reviews and ratings.
- **Trip Planner**, **Packing checklist**, **Directory** and **Emergency hub** (contact numbers).
- **Trip Cost Estimator:** distance-based estimate (Haversine distance with a road factor), travel style (budget, standard, comfort), peak-season factor, transfer cost and an editable plan with a live total.
- **Budget Planner:** splits a budget into transport, hotel, food, local transport, extras and a buffer, and compares destinations.
- **Admin panel:** full CRUD for destinations, protected by a role check.
- **JSON REST API:** read-only endpoint for destinations.

## Tech stack

| Layer | Technology |
|---|---|
| Front-end | HTML5, Tailwind CSS (CDN), vanilla JavaScript |
| Back-end | PHP 8 (plain PHP, MVC style for the planning modules) |
| Database | MySQL (InnoDB) accessed with PDO |
| Server | Apache (XAMPP locally, InfinityFree in production) |
| Version control | Git and GitHub |

## Security

-**SQL injection:** PDO prepared statements everywhere; database errors show only a general message.
- **XSS:** all output escaped with `htmlspecialchars`; the live search escapes values before inserting them into the page.
- **CSRF:** a random token in every POST form, checked with `hash_equals` (returns `419` when invalid).
- **Passwords:** `password_hash()` and `password_verify()`.
- **Sessions:** session ID regenerated at login; cookies are `HttpOnly`, `SameSite=Lax` and `Secure` on HTTPS.
- **Brute force:** 5 failed logins lock the account for 5 minutes.
- **Access control:** central login guard for all pages except the landing, login and register pages; admin pages re-check the role in the database on every request (`403` if not admin).
- **Safe redirects:** the post-login redirect only accepts paths inside `/pothik/`.
- **Logout:** POST-only with a CSRF token.
- **Secrets:** `config/config.php` is git-ignored; only `config.example.php` is committed.

## REST API

Read-only JSON endpoint: `GET /pothik/api/destinations.php`

| Parameter | Description |
|---|---|
| `id` | Return one destination |
| `q` | Search in name, division and district |
| `category` | Filter by category id |
| `page` | Page number (default 1) |
| `limit` | Items per page (1 to 50, default 10) |

Example: `/pothik/api/destinations.php?q=cox&limit=5`

```json
{
  "meta": { "total": 2, "page": 1, "limit": 5, "pages": 1 },
  "data": [
    {
      "id": 1,
      "name": "Cox's Bazar",
      "division": "Chattogram",
      "district": "Cox's Bazar",
      "description": "...",
      "best_season": "November to March",
      "avg_daily_cost": "3500.00",
      "latitude": "21.427200",
      "longitude": "92.005800",
      "image": "cox-bazar.jpg",
      "category": "Beach"
    }
  ]
}
```

Responses: `200` OK, `404` unknown id, `405` for methods other than GET. The destinations page uses this endpoint for live search.

## Project structure

```
pothik/
├── index.php                  Landing page (guests) / home (logged in)
├── login.php, register.php, logout.php
├── destinations.php           List, search, filter, pagination, live search
├── destination.php            Details and reviews
├── trips.php, packing.php, directory.php, emergency.php
├── estimate.php, budget.php   Entry files for the MVC modules
├── admin/                     Admin panel (destination CRUD)
├── api/destinations.php       JSON API
├── app/
│   ├── controllers/           EstimateController, BudgetController, ...
│   ├── models/
│   ├── services/              CostCalculator
│   └── views/
├── includes/                  header, footer, csrf, admin_guard, functions
├── config/                    config.example.php (config.php is git-ignored)
├── database/                  pothik_db.sql (structure), seed.sql (data)
├── assets/images/             Destination photos and CREDITS.txt
└── tools/                     Image download script
```

## Local setup (XAMPP)

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Copy this project to `C:\xampp\htdocs\pothik`.
3. Open phpMyAdmin, create a database named `pothik_db` (collation `utf8mb4_general_ci`), and import `database/pothik_db.sql`, then `database/seed.sql`.
4. Copy `config/config.example.php` to `config/config.php` and set your database credentials (XAMPP default: host `localhost`, user `root`, empty password).
5. Open http://localhost/pothik/ and register an account.
6. To make an account an administrator, run in phpMyAdmin:
   ```sql
   UPDATE users SET role = 'admin' WHERE email = 'your@email.com';
   ```

## Deployment

The project is deployed on InfinityFree shared hosting (PHP and MySQL): the files are uploaded to `htdocs/pothik`, the database is imported with phpMyAdmin, and a server-side `config/config.php` holds the hosting credentials (never committed to Git). File names are case-sensitive on Linux hosting.

## Known limitations

- Destination and cost data are estimates entered by hand and should be verified and updated regularly.
- No idle-session timeout and no automated tests yet.
- The planning modules use MVC; simpler pages are still procedural scripts (no single front controller or router).
- Tailwind CSS is loaded from the CDN, which is not recommended for production.

## Credits

- Destination photos from Wikimedia Commons; authors and licences are listed in `assets/images/CREDITS.txt`.
- Hotel, restaurant and hospital listings from Google Maps; bus and train fares from published news and BRTA reports.
- Styling with [Tailwind CSS](https://tailwindcss.com/).

## AI use disclosure

AI assistance (Claude by Anthropic) was used for parts of this project. 
## Author

**Developed by <a href="https://github.com/apupaul-ai" target="_blank" rel="noopener noreferrer" class="underline hover:text-yellow-300">Apu Paul</a>**: Department of Computing and Information System, Daffodil International University.
GitHub: [@apupaul-ai](https://github.com/apupaul-ai)