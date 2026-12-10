# BorrowBuddy – Full Stack

Campus peer-to-peer borrowing app. Students list items, send borrow requests, owners accept or reject, and both sides track handover and return.

## Tech stack
| Layer     | Technology |
|-----------|------------|
| Front end | HTML, CSS, vanilla JavaScript (single-page app, hash routing) |
| Back end  | Node.js + Express REST API |
| Database  | SQLite (Node's built-in `node:sqlite`, no separate DB server) |
| Auth      | bcrypt password hashing + JWT tokens |

## Run it
1. Install **Node.js 22.13 or newer** (`node -v` to check).
2. In this folder:
   ```
   npm install
   npm start
   ```
3. Open http://localhost:3000

The database file `borrowbuddy.db` is created and filled with demo data on first start.
Demo logins (password `demo123`): aarav@campus.edu, meera@campus.edu, rohan@campus.edu
Start fresh any time with `npm run reset-db`.

Optional environment variables: `PORT` (default 3000), `JWT_SECRET` (set a long random value before deploying), `DB_FILE`.

## Folder structure
```
borrowbuddy/
├── package.json
├── public/                  ← FRONT END
│   ├── index.html           page shell + all CSS
│   └── app.js               UI, routing, API calls
└── server/                  ← BACK END
    ├── server.js            Express app, mounts routes, serves /public
    ├── schema.sql           DATABASE tables
    ├── db.js                DB connection + demo seed data
    ├── auth.js              JWT sign/verify middleware
    ├── helpers.js           shared queries (availability, date clashes, notifications)
    └── routes/
        ├── auth.js          signup / login
        ├── state.js         one call that loads everything for the UI
        ├── items.js         add / edit / delete listings
        ├── requests.js      borrow request workflow
        ├── notifications.js mark read
        └── users.js         edit profile
```

## API
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| POST | /api/auth/signup | – | Create account, returns token |
| POST | /api/auth/login | – | Log in, returns token |
| GET | /api/state | optional | Items, users, my requests and notifications |
| POST | /api/items | ✔ | List a new item |
| PUT | /api/items/:id | owner | Edit a listing |
| DELETE | /api/items/:id | owner | Remove a listing (blocked while borrowed) |
| POST | /api/requests | ✔ | Send a borrow request |
| PATCH | /api/requests/:id | owner/borrower | `{status}`: Accepted, Rejected, Cancelled, Borrowed, Returned |
| PATCH | /api/notifications/read-all | ✔ | Mark all read |
| PATCH | /api/notifications/:id/read | ✔ | Mark one read |
| PUT | /api/users/me | ✔ | Update profile |

## Database tables
- **users** – name, email (unique), password_hash, college, dept, year, phone
- **items** – owner_id → users, category, condition, price/day, availability window, pickup location, optional image, soft-delete flag
- **requests** – item_id → items, borrower_id → users, pickup/return dates, status, borrowed_on, returned_on
- **notifications** – user_id → users, text, is_read

## Request lifecycle
`Pending → Accepted → Borrowed → Returned` (or `Rejected` / `Cancelled`).
The server enforces every rule: only the owner can accept/reject, only the borrower can cancel, approved bookings can't overlap, you can't borrow your own item, and dates must sit inside the item's availability window. Other users' email and phone stay private; the owner's phone is shown to a borrower only after their request is accepted.
