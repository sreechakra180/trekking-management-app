# Architecture: Trekking Management App

## Overview

Small trekking groups juggle treks, guides and bookings in chats and spreadsheets, so slots get oversold and nobody knows who is joining. One place for trek organisers to publish treks, approve guides and take bookings.

## Diagram

```mermaid
flowchart LR
  n0["Browser<br/><small>Bootstrap pages</small>"]
  n1["Flask routes<br/><small>app.py</small>"]
  n2["Role checks<br/><small>Session based</small>"]
  n3["Jinja templates<br/><small>Admin, staff, user</small>"]
  n4["SQLite<br/><small>users, treks, bookings</small>"]
  n0 --> n1
  n0 --> n2
  n1 --> n3
  n2 --> n3
  n3 --> n4
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| Application | `app.py` | Routes, roles, database setup |
| Templates | `templates/` | Pages for each role |
| Styles | `static/` | CSS |
| Schema drawing | `trekking_schema.png` | Database diagram |
| Report | `Trekking_Management_App_Report.pdf` | Course report |

## Data flow

1. A visitor registers as trekker or staff
2. Admin approves staff accounts
3. Admin creates treks and assigns staff
4. A trekker books, and slots go down
5. Staff and admin see the participant list

## Key design decisions

- One Flask file keeps a course project easy to follow
- The admin account is seeded, so there is no public admin sign-up
- The database is created on first run

## Limitations and current status

**Status:** Completed - live tested locally

- The default admin password is published in the README: change it before any real use
- Approvals and deletes use GET links, which is unsafe on a public site
- An unfinished git merge had broken all pages; working files were restored to the current branch's version
- Passwords are stored and compared as plain text: hash them before any real use
- The session secret is fixed in the code, and the app starts in debug mode
