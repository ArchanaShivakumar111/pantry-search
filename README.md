# Pantry Search

**Connecting surplus food to nearby recipients through ingredient similarity search**

DBMS Experiential Learning – Level 3 Project, PES University

| Team member | SRN |
| --- | --- |
| Archana Shivakumar | PES1UG24CS078 |
| Arundhati K | PES1UG24CS083 |

## About the project

Restaurants, hostel messes and households often have extra food that goes to waste, while NGOs, students and families nearby could use it. Pantry Search lets donors post surplus food and lets recipients find it, reserve it and pick it up before it expires.

Recipients can search in two ways:

- **Keyword search** using PostgreSQL full-text search.
- **Smart ingredient match** using vector embeddings, so a search for "greens" can find "Spinach and carrots" even though the words don't match. If the search box is left empty, the recipient's pantry is used as the search.

The app also suggests recipes based on a recipient's pantry and the food they've reserved.

## Features

**Donor:** post food listings, see and delete their own listings, see who reserved their food and mark it as picked up.

**Recipient:** keyword and smart search, reserve and cancel food, rate the donor after pickup, manage a pantry, get and save recipe suggestions.

**Admin:** dashboard with reports (food per category, active donors, listings by status, donor statistics), manage categories and users, and expire old listings.

## Tech stack

| Part | Used |
| --- | --- |
| Frontend and backend | Next.js (App Router, Route Handlers) with Tailwind CSS |
| SQL database | PostgreSQL 16 |
| Vector database | pgvector (in a separate `vec` schema) |
| Embedding model | `Xenova/all-MiniLM-L6-v2` via Transformers.js (384 dimensions, runs locally) |
| Database driver | `pg` (node-postgres), raw SQL with parameters |
| Authentication | bcrypt password hashes, JWT in an httpOnly cookie (`jose`) |
| Running the database | Docker (`pgvector/pgvector:pg16`) |

## Database highlights

- 7 relational tables: `users`, `category`, `food_listing`, `reservations`, `reviews`, `pantry_items`, `saved_recipes`
- 2 vector tables: `vec.listing_embeddings`, `vec.recipes` (HNSW indexes, cosine distance)
- Transaction with row locking (`reserve_listing` with `FOR UPDATE`) so two people can't reserve the same food
- Triggers: expiry check, review check, automatic `rating_avg` update, listing status sync
- Stored functions: `reserve_listing()`, `expire_old_listings()`
- Views: `v_available_listings`, `v_donor_stats`
- Indexes, including a partial unique index and a GIN full-text index
- Validation at database level with `CHECK`, `NOT NULL`, `UNIQUE` and foreign keys

## Requirements

- Node.js 20.6 or newer
- Docker Desktop (must be running)
- Git

## Setup and running

1. Clone the repository and install the packages:

   ```
   git clone https://github.com/ArchanaShivakumar111/pantry-search.git
   cd pantry-search
   npm install
   ```

2. Create your `.env` file from the example:

   ```
   copy .env.example .env
   ```

   On macOS or Linux use `cp .env.example .env`. The database runs on port **5433** so it doesn't clash with any PostgreSQL already installed on your machine.

3. Start the database:

   ```
   docker compose up -d
   ```

4. Create the tables and load the sample data. This wipes and rebuilds the database, then creates the embeddings for listings and recipes. The first run downloads the embedding model (about 25 MB), so it needs internet.

   ```
   npm run db:setup
   ```

5. Start the app:

   ```
   npm run dev
   ```

6. Open http://localhost:3000

To open a SQL prompt on the database, run `npm run db:shell` (type `\q` to leave).

## Sample logins

All sample accounts use the password `password123`.

| Role | Email |
| --- | --- |
| Admin | admin@pantry.com |
| Donor | annapoorna@pantry.com, hostel@pantry.com, priya@pantry.com |
| Recipient | asha@pantry.com, ravi@pantry.com, meena@pantry.com |

## Project structure

```
app/                Next.js pages and API routes (app/api/...)
lib/                Database pool, auth helpers, error messages, embedding helper
db/                 SQL files (numbered files run in order by db:setup)
  ddl_demo.sql        ALTER and DROP demonstration (run by hand)
  queries_*.sql       Important queries for the demo (run by hand)
scripts/            Database setup, embedding and recipe seeding scripts
data/recipes.json   50 recipes used for suggestions
docker-compose.yml  PostgreSQL + pgvector container
.env.example        Example environment variables
```

## Contribution

| Archana Shivakumar | Arundhati K |
| --- | --- |
| Project setup, Docker and database scripts | Setup tested on her laptop |
| `users`, `category`, `food_listing` tables | `reservations`, `reviews`, `pantry_items`, `saved_recipes` tables |
| Views, indexes, full-text search, expiry trigger, expire function, DDL demo | Reservation transaction, review, rating and status triggers |
| Listing embeddings | Embedding helper, recipes, smart search, recipe suggestions |
| Login, register, categories, listings and admin stats APIs | Reservations, reviews, pantry, search, recipes and admin user APIs |
| Login, register, donor and admin pages | Search, pantry, recipes and reservations pages |
