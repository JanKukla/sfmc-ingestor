# SFMC Ingestor

An AI-powered chatbot that validates CSV files against a Salesforce Marketing Cloud Data Extension schema and ingests the data — protected behind a login screen.

---

## Architecture

```
Browser (React)
   │
   ├─ POST /api/sfmc-ingest  ──▶  Vercel Serverless Function
   │                                    │
   │                                    ├─ Reads SFMC_CLIENT_SECRET from env
   │                                    ├─ Fetches SFMC OAuth token
   │                                    └─ Upserts rows into Data Extension
   │
   └─ POST https://api.anthropic.com/v1/messages  (Claude AI)
```

SFMC credentials **never touch the browser** — they live only in Vercel environment variables.

---

## Data Extension Schema

| Field | Type         | Required | Primary Key | Max Length |
|-------|--------------|----------|-------------|------------|
| Email | EmailAddress | ✅        | ✅           | 254        |
| SK    | Text         | ✅        |             | 50         |
| Name  | Text         |          |             | 50         |

---

## Deploy to Vercel

### 1. Install Vercel CLI
```bash
npm install -g vercel
```

### 2. Clone / init project
```bash
cd sfmc-ingestor
npm install
```

### 3. Deploy
```bash
vercel
```

### 4. Set Environment Variables
In the Vercel dashboard → Project → Settings → Environment Variables, add:

| Key                | Value                                      |
|--------------------|--------------------------------------------|
| SFMC_CLIENT_ID     | tjsgglvk14ivlwn7npz3hq6l                  |
| SFMC_CLIENT_SECRET | Ky9XIPgX6PA2zng76GlphfEf                  |
| SFMC_SUBDOMAIN     | mcqh779j36zt3vg-882q0dpmyqg8              |
| SFMC_MID           | 515002487                                  |
| ALLOWED_ORIGIN     | https://your-app.vercel.app               |

### 5. Redeploy after setting env vars
```bash
vercel --prod
```

---

## Local Development

```bash
# Install dependencies
npm install

# Run Vite dev server (frontend on :5173)
npm run dev

# In a separate terminal, run Vercel dev (serves /api functions on :3001)
npx vercel dev
```

---

## App Credentials (change these before going to production!)

| Username | Password  |
|----------|-----------|
| admin    | admin123  |
| demo     | demo123   |

To change: edit `USERS` array in `src/App.jsx` or move to a backend auth endpoint.

---

## CSV Format

Your CSV must include these columns (in any order):

```csv
Email,SK,Name
john@example.com,SUB001,John Smith
jane@example.com,SUB002,Jane Doe
```

- `Email` — valid email address, required
- `SK` — subscriber key, required, max 50 chars
- `Name` — display name, optional, max 50 chars

---

## Next Steps / Upgrades

- [ ] Replace simple login with Auth0 for proper multi-user auth
- [ ] Add row-level error download (export failed rows as CSV)
- [ ] Add ingestion history log
- [ ] Support multiple Data Extensions via dropdown
- [ ] Add rate limiting to `/api/sfmc-ingest`
