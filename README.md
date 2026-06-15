# Firebase Live Dashboard Starter

This package contains a Firebase-ready dashboard for:
- Room bookings
- Cafe bills
- Purchases
- Expenses

## Files
- `index.html` — dashboard app
- `firebase.json` — Firebase Hosting config
- `database.rules.json` — Realtime Database rules
- `README.md` — setup instructions

## Setup
1. Create a Firebase project.
2. Enable **Realtime Database**.
3. Paste your Firebase config into `index.html`.
4. Deploy with Firebase Hosting.

## Database path
All entries are stored under:
- `entries/`

Each record includes:
- id
- date
- category
- description
- amount
- payment
- room
- party
- notes
- createdAt

## Security note
The included rules are open for testing only. For production, add authentication and restrict writes.