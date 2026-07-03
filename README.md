# CineConnect — Movie Community Management System

A full-stack social platform for movie enthusiasts built as a Database Management Systems project. Users can explore movies, write reviews, join discussions, chat with friends, and organize watch parties. Admins get a full dashboard with moderation tools, audit logs, and reporting.

---

## What It Does

**For Users**
- Browse, search, and discover movies with trending and top-rated lists
- Create watchlists and write reviews
- Post in discussion forums and like/comment on posts
- Send friend requests and chat with friends (friends only)
- Create and join watch party events

**For Admins**
- Manage movies, users, and reported content
- View audit logs and activity reports
- Full dashboard with platform statistics

---

## Tech Stack

`Node.js` `Express` `MySQL` `HTML5` `CSS3` `JavaScript` `Session Auth`

**Database:** Views · Stored Procedures · Triggers · Functions · GRANT/REVOKE Role-Based Access

---

## Project Structure

```
deliverable-3/
├── backend/         → Node.js Express server, controllers, routes, auth middleware
├── frontend/        → 21 HTML pages + CSS + JS
└── database/        → schema.sql, views.sql, procedures.sql, triggers.sql, privileges.sql
```

---

## Setup & Run

**1. Database — run SQL files in this order:**
```sql
source database/schema.sql;
source database/views.sql;
source database/procedures.sql;
source database/functions.sql;
source database/triggers.sql;
source database/privileges.sql;
```

**2. Configure backend:**
```bash
cd deliverable-3/backend
cp config/.env.example .env
# Fill in your MySQL credentials and session secret
npm install
npm start
```

**3. Open the app:**
- Frontend + API: `http://localhost:3000`

---

## Sample Login Credentials

| Role | Email | Password |
|---|---|---|
| User | alice@email.com | pass123 |
| Admin | admin1@movie.com | adminpass |

---

## Database Highlights

- **9 Stored Procedures** — reviews, watchlists, friend requests, watch parties, recommendations
- **6 Functions** — friend count, activity score, unread messages, event capacity
- **5 Triggers** — auto-update ratings, view counts, notifications, self-like prevention
- **7 Views** — top movies, active users, upcoming events, audit log summary
- **3 User Roles** — `movie_admin`, `movie_user`, `movie_readonly`

---

*Built as part of Database Management Systems coursework at FAST-NUCES Islamabad.*
