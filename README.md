# SponsorMatch — Sponsor Recommendation System
> Frontend + FastAPI backend for recommending sponsors to event organizers

---

## Files
```
app/
├── main.py           ← FastAPI backend (SBERT + FAISS logic)
├── index.html        ← Frontend (open directly in browser)
└── requirements.txt  ← Python dependencies
```

---

## Setup & Run (One Time)

### Step 1 — Install Python dependencies
```bash
pip install -r requirements.txt
```
> First run will also download the SBERT model (~80MB). This happens automatically.

### Step 2 — Start the backend
```bash
uvicorn main:app --reload
```
You should see:
```
Loading SBERT model...
Building index from GitHub data...
Ready!
```

### Step 3 — Open the frontend
Just open `index.html` in your browser (double-click it).

---

## Usage

### Tab 1 — Find Sponsors
1. Click any organizer card to select them
2. Set how many recommendations you want (Top N)
3. Click **Get Recommendations →**
4. Click **Download CSV** to save results

### Tab 2 — All Recommendations
1. Set Top N per organizer
2. Click **Generate All →**
3. See full table of all organizer × sponsor matches
4. Click **Download CSV** to save the full table

### Refresh Data Button (top right)
When your boss updates the CSV files on GitHub,
click **Refresh Data** — the system will re-fetch
the latest data and rebuild the index automatically.
No restart needed.

---

## Notes
- Backend runs on http://localhost:8000
- Frontend talks to backend via localhost — keep the terminal open while using the app
- The SBERT model is downloaded once and cached locally after first run
