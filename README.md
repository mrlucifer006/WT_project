# Event Entry & Verification System

A web app for event check-in. Staff register a participant, the system creates an encrypted QR pass and sends it over WhatsApp, and scanning the pass at the gate verifies entry and starts a timed session.

**Front end:** https://mrlucifer006.github.io/WT_project/

## Features

- QR passes encrypted with Fernet
- Pass delivery and session messages through WhatsApp
- Session timer with start, warning and end notices
- Entry log in CSV, with statistics, participant and server-health pages

## Tech stack

Python, FastAPI, neonize (WhatsApp), `cryptography`, `qrcode`, HTML, JavaScript, Tailwind CSS

## How to run

```bash
cd backend
pip install -r requirements.txt
python run.py          # http://localhost:5000
```

Create `backend/.env` first and set your own `ADMIN_USERNAME`, `ADMIN_ID` and `ADMIN_PASSWORD`. Then set `BACKEND_URL` in `frontend/config.js` to your server and open `frontend/index.html`.

## Notes

- **Coursework:** Assignment I for Web Technology (U21CS501) at KPRIET.
- Built as a demo. Some API routes, including the CSV download and session list, have no server-side login check, so don't use it with real participant data.
- `run.py` still mentions Google Sheets, but entries are stored in `transactions.csv`.
- See the [user guide](user_guide.md) and the older [developer guide](developer_guide.md).
