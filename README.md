<img src="docs/card.svg" width="100%" alt="Event management platform: registrations, sponsors, accommodation and payments on Node.js, Express and MySQL, with joined reports.">

# Event management platform

A web app for running a multi-event festival (NaSCon): participants register for events, sponsors sign up and pay, visitors request accommodation, and organisers get reports. One Express server serves both the pages and a JSON API over a MySQL database.

![Website preview](docs/preview/website-preview.svg)

## What it does

| Area | Details |
|---|---|
| Registration | Sign-up for events, with a capacity check so an event cannot be overbooked |
| Sponsors | Sponsorship categories, sponsor onboarding and payment records |
| Accommodation | Requests and the matching payment written in one transaction, so neither is saved without the other |
| Reports | Participation per event and category, top events, total funds, sponsors with payments, accommodation; built with joins, `COUNT`, `SUM` and `GROUP_CONCAT` |
| Lookups | Events, organisers, judges, venues, schedules, admins |

The schema links 14 tables, among them events, participants, event participants, sponsors, sponsorship categories, sponsor payments, accommodation, accommodation requests and payments, venues, judges, schedules and organisers.

![Database connection flow](docs/preview/database-connection.svg)

## How it works

```mermaid
flowchart LR
    B[Browser<br/>static HTML pages] --> X[Express server<br/>server.js]
    X --> A[JSON API<br/>/api/...]
    A --> P[mysql2 pool]
    P --> D[(MySQL)]
```

## Quick start

Needs Node.js 20 and a MySQL server with the `nascon` schema.

```bash
npm install
cp .env.example .env     # set DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_NAME, PORT
npm start                # http://localhost:3000
```

## API

| Method | Endpoints |
|---|---|
| GET | `/api/events`, `/api/participants`, `/api/participants/:id`, `/api/sponsors`, `/api/sponsors/:id`, `/api/categories`, `/api/accommodations`, `/api/organizers`, `/api/judges`, `/api/venues`, `/api/schedules`, `/api/admins` |
| POST | `/api/register`, `/api/sponsors`, `/api/payments`, `/api/accommodations/request` |
| Reports | `/api/reports/event-participation`, `participant-details`, `category-participation`, `top-events`, `total-funds`, `sponsors-with-payments`, `sponsors-by-category`, `accommodations` |

## Where it falls short

- **No live demo.** It needs a Node host and a MySQL database, so it cannot run on GitHub Pages.
- **The SQL schema file is not in the repo**, so you need the `nascon` database to run it.
- **The login page has no server-side check, and the report endpoints are open.** There are no automated tests either. It is a database course project, not a hardened service.

## Built with

Node.js, Express, MySQL (`mysql2`), dotenv, HTML and CSS.

## Author and licence

Built by [Munaza Tariq](https://github.com/munazat). No licence has been chosen yet.
