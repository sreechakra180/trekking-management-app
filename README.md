# Trekking Management App

One place for trek organisers to publish treks, approve guides and take bookings.

<!-- demo:start -->
[![Watch the demo of Trekking Management App](./demo-thumbnail.jpg)](https://drive.google.com/file/d/1DQguPmDM2jKkR5u0z-JvRi6o8pdWfrkC/view)

**[Watch the video on Google Drive](https://drive.google.com/file/d/1DQguPmDM2jKkR5u0z-JvRi6o8pdWfrkC/view)** (3:25, AI voice) · [Architecture](./ARCHITECTURE.md)

**Status:** Completed - live tested locally
<!-- demo:end -->

## The problem

Small trekking groups juggle treks, guides and bookings in chats and spreadsheets, so slots get oversold and nobody knows who is joining.

## What it does

- Three roles: admin, trek staff and trekker
- Staff accounts need admin approval
- Trek creation with slots, dates and difficulty
- Booking and cancellation with slot counts
- Participant lists for each trek
- Small JSON API for treks

## How it works

```mermaid
flowchart LR
    n00["Browser<br/>Bootstrap pages"]
    n10["Flask routes<br/>app.py"]
    n11["Role checks<br/>Session based"]
    n20["Jinja templates<br/>Admin, staff, user"]
    n30["SQLite<br/>users, treks, bookings"]
    n00 --> n10
    n00 --> n11
    n10 --> n20
    n11 --> n20
    n20 --> n30
```

## Components

| Part | Where | What it does |
|---|---|---|
| Application | not published | Routes, roles, database setup |
| Templates | not published | Pages for each role |
| Styles | not published | CSS |
| Schema drawing | not published | Database diagram |
| Report | not published | Course report |

## Design decisions

- One Flask file keeps a course project easy to follow
- The admin account is seeded, so there is no public admin sign-up
- The database is created on first run

## Built with

Python, Flask, Jinja2, SQLite, Bootstrap 5

## Known limits

- Set your own admin password before any real use
- Approvals and deletes use GET links, which is unsafe on a public site
- An unfinished git merge had broken all pages; working files were restored to the current branch's version

## Not in this repository

- The code. This is graded IIT Madras coursework, and the course rules do not allow it in a public repository. It can be added after the final grade, if the course allows it.
