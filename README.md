<p align="center">
  <img alt="" src="docs/icon.svg" width="56" />
</p>
<h1 align="center">Palco Aberto</h1>
<p align="center">
  See who is on stage now, who plays next and when, on nights with several live acts.
</p>
<p align="center">
  <a href="https://geisiel.com"><b>Portfolio</b></a>
</p>

<p align="center">
  <img alt="An event page: Banda Horizonte is on stage now, Maria Santos is next, and the full schedule is below" src="docs/event.png" width="720" />
</p>

This is a college project. "Palco Aberto" is Portuguese for "open stage", and the site itself is in Portuguese.

## Who can do what

Anyone can browse events, schedules and artists without an account. The rest depends on the type of account:

| Account | What it can do |
| --- | --- |
| Default | Create an artist profile, which turns the account into a participant |
| Participant | Edit their own profile and see when they perform |
| Administrator | Manage events, artists, performances and the other accounts |

Everyone who signs up starts with a default account. Artists and events that still have performances can't be deleted.

## How it works

The server compares its clock with the schedule each time someone opens an event, and builds the page with the current act and the next one already marked.

Passwords are stored as bcrypt hashes. After signing in, the browser keeps a signed token in a cookie that page scripts can't read, and it expires after 8 hours. The account type is read from the database on every request, so a change made by the administrator takes effect right away.

## Limits

- An open page doesn't update by itself. Reload it to see the current act.
- Two acts can be booked on the same stage at the same time, and the site doesn't warn about it.
- There is no way to recover a forgotten password.
- Events can't run past midnight, because an act has to end on the day it starts.

## Tech stack

- [Express](https://expressjs.com) 5 with [EJS](https://ejs.co) templates, so the pages are built on the server
- SQLite through [better-sqlite3](https://github.com/WiseLibs/better-sqlite3), which keeps all the data in one file
- [Bootstrap](https://getbootstrap.com) 5, served by the app itself

## Running it

You need [Node.js](https://nodejs.org) 22.9 or newer.

```bash
git clone https://github.com/GeisielMelo/palco-aberto.git
cd palco-aberto
npm install
npm start
```

The site opens at <http://localhost:3000>. Restarting it signs everyone out. To avoid that, copy `.env.example` to `.env` and set `JWT_SECRET`. You can also change the port there.

It comes with two events, four artists and three accounts, all made up:

| Account | Email | Password |
| --- | --- | --- |
| Administrator | `admin@palcoaberto.local` | `admin` |
| Participant | `joao@palcoaberto.local` | `joao` |
| Default | `carla@palcoaberto.local` | `carla` |

The sample events are from September and October 2026. To see an act marked as current, sign in as the administrator, move an event to today and give one of its acts the current time.

`npm run seed` deletes everything in the database and puts the sample data back.
