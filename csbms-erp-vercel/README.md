# CSBMS ERP — Vercel Deployment Package

Interactive, bilingual (**English / Marathi**) Cold Storage Business Management System prototype preloaded with a **Pune District 9,000 MT** demo dataset.

## Package Contents
- `index.html` — Complete self-contained CSBMS ERP web application (Executive Dashboard, Chambers & Inward, FIFO/FEFO Dispatch, Finance & P&L, AI Forecast & Assistant, Approvals & Audit)
- `vercel.json` — Vercel static hosting config, SPA rewrite, and HTTP security headers
- `package.json` — Project metadata and local preview script

## Deploy to Vercel (3 Options)

### Option 1: Vercel CLI (Fastest)
1. Unzip `csbms-erp-vercel.zip` into a local folder.
2. Open a terminal in that folder and run:
   ```bash
   npx vercel
   ```
3. Accept the default prompts (Framework Preset: **Other**, Build Command: leave empty / default, Output Directory: `.`).
4. For production URL deployment, run:
   ```bash
   npx vercel --prod
   ```

### Option 2: GitHub + Vercel Dashboard
1. Extract the ZIP and push the files to a new GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import that repository.
3. Set **Framework Preset** to `Other` and **Output Directory** to `.` (root).
4. Click **Deploy**.

### Option 3: Local Preview Before Deploying
Double-click `index.html` to open directly in Google Chrome, or run:
```bash
npm run dev
```
Then open `http://localhost:5173`.
