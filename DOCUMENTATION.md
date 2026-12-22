# Data Detective — Project Documentation

> **Intelligent CSV Investigation Platform** · Version **2.2** · Released **December 2026**  
> Created by **Vetriivel PM** ([GitHub](https://github.com/Vetriivel-Data) · [LinkedIn](https://www.linkedin.com/in/vetriivel-pm-71666b409) · `vetriivel.pm.2027@rkmwshomr.org`)

---

## 1. Project Overview & Objective

**Data Detective** is a Python and Streamlit web application built to make CSV data inspection, quality auditing, visualization, cleaning, and version comparison fast, approachable, and reliable.

### Main Objectives

- **Accelerate Data Auditing:** Automatically detect missing values, duplicate rows, constant columns, and statistical outliers before a dataset reaches a report or machine-learning model.
- **Deliver Instant Visual Insights:** Provide 25 interactive chart types that adapt dynamically to the uploaded dataset's numerical, categorical, date, and text columns.
- **Support Frictionless & Private Workflows:** Offer complete functionality in **Guest Mode** (no login required, no history saved) alongside optional **Google Sign-In** that unlocks a private, privacy-friendly **My Analytics History**—saving only metadata, summaries, and generated JSON reports without ever storing raw CSV rows.
- **Enable Safe Data Cleaning & Comparison:** Keep the original uploaded CSV untouched while offering one-click cleaning, dataset diffing, and downloadable CSV/JSON reports.
- **Collect & Manage User Feedback:** Provide a built-in visitor feedback form backed by SQLite with a password-protected admin dashboard for triage and export.

---

## 2. Key Features

### 2.1 Investigation Dashboard

- Displays dataset badge with filename and dimensions (`rows × columns`).
- Key metric cards: **Total Rows**, **Total Columns**, **Missing Cells**, and **Duplicate Rows**.
- **Data Quality Score (0–100):** Weighted formula based on missing-cell percentage (`70%`) and duplicate-row percentage (`30%`), paired with a progress bar and status badge (`Excellent`, `Good`, `Needs attention`, or `Poor`).
- **Column Types** breakdown chart (Numerical, Categorical, Other) and **Missing Values by Column** chart.
- Paginated **Dataset Preview** (first 10 rows).

### 2.2 Data Explorer

- Real-time column name search filter.
- Row sorting by any visible column (or original order) in ascending or descending order, safely handling mixed data types.
- Paginated styled HTML table viewer (`100` rows per page) with sticky dark header, tabular numeric alignment, missing-value indicators (`—`), and hover tooltips for truncated values.
- **Column Information** table (column name, dtype, missing count, unique count).
- Expandable **Statistical Summary** (`describe(include="all")`).

### 2.3 Quality Inspector

- High-level quality metrics: **Missing Cells**, **Duplicate Rows**, and **Constant Columns**.
- Detailed per-column **Missing Values** report with counts and percentages.
- Duplicate-row detection summary and explicit listing of constant columns (columns with `<= 1` unique value including nulls).

### 2.4 Anomaly Detection

- Detects numerical outliers across every numeric column using the **Interquartile Range (IQR)** method (`Q1 - 1.5 × IQR` to `Q3 + 1.5 × IQR`).
- Summary table of outlier counts by column.
- Interactive column selector showing lower threshold, upper threshold, detected outlier count, filtered outlier values table, and a **theme-aware Matplotlib box plot**.

### 2.5 Visual Analytics (25 Interactive Chart Types)

Organized into 6 families via a segmented control, powered by Plotly (plus WordCloud for text) with hover values, zoom/pan, and automatic 5,000-row sampling for heavy point plots:

| Family             | Count | Chart Types                                                                                                  |
| ------------------ | :---: | ------------------------------------------------------------------------------------------------------------ |
| **Comparison**     |   5   | Bar Chart, Column Chart, Grouped Bar, Stacked Bar, Radar Chart                                               |
| **Trends**         |   3   | Line Chart, Area Chart, Candlestick                                                                          |
| **Distribution**   |   4   | Histogram, Box Plot, Violin Plot, KDE Plot                                                                   |
| **Relationship**   |   4   | Scatter Plot (with optional trend line), Bubble Chart, Correlation Heatmap (`pearson`/`spearman`), Pair Plot |
| **Part-to-Whole**  |   5   | Pie Chart, Donut Chart, Treemap, Sunburst, Waterfall                                                         |
| **Flow & Special** |   4   | Funnel, Sankey, Choropleth Map (`country names`, `ISO-3`, `USA-states`), Word Cloud                          |

Automatically detects numeric, category, date, and text columns, displays column-count badges, and shows friendly guidance whenever a chart requires column types not present in the dataset.

### 2.6 Clean & Export

- Non-destructive cleaning options (original CSV remains unchanged):
  - **Remove duplicate rows** (enabled by default)
  - **Fill numerical missing values with median**
  - **Fill categorical missing values with mode**
- Live comparison metrics: **Original Rows**, **Cleaned Rows**, and **Remaining Missing Cells**.
- Cleaned data preview (first 20 rows).
- One-click exports: **Download Cleaned CSV** and **Download JSON Report**.
- **Save Cleaning Summary to My History** button (for signed-in Google users).

### 2.7 Dataset Comparison

- Compares an **Old CSV** (primary uploader) against a **New CSV** (secondary uploader) using a user-selected unique ID column.
- Validates common columns, missing IDs, and duplicate IDs before diffing.
- Displays counts and expandable views for **New Records**, **Deleted Records**, and **Modified Records** (field-level `old` → `new` JSON diff).
- Exports **Comparison Report (JSON)** and Excel-friendly UTF-8-SIG **Comparison Report (CSV)** flattened to `Record ID | Change Type | Column | Old Value | New Value`.
- Automatically saves a privacy-friendly comparison summary (counts and column names only—no raw rows) to history for signed-in users.

### 2.8 Guest Mode & Google Sign-In (OAuth 2.0 / OIDC)

- **Guest Mode (default):** Users can upload CSVs and use every analytics, quality, visualization, cleaning, and comparison tool without logging in. No history is recorded and the `My History` navigation item stays hidden.
- **Google Sign-In (optional):** Powered by Streamlit's native OpenID Connect auth (`st.login`, `st.logout`, `st.user`) and `Authlib`:
  - Theme-matched **Continue with Google** button with the official Google icon in the sidebar.
  - Displays user's **name**, **email**, and **profile picture** (with `referrerpolicy="no-referrer"` and automatic initial-avatar fallback if unavailable or invalid).
  - Seamless **Sign out** button clearing session state while preserving saved database history.
  - Built-in **Setup Dialog** automatically guides configuration if clicked before credentials are added.

### 2.9 My Analytics History (Per-Google-Account)

- Exclusive to signed-in Google users, strictly isolated using each account's unique Google Account ID (`sub` OIDC claim).
- **Privacy-friendly storage:** Saves only metadata, quality metrics, summary text, and generated JSON reports in `history.db`—**original CSV files and raw cell values are never stored**.
- **Smart deduplication & enrichment:** Creates one record per uploaded file per session and updates its analysis label/summary as the user explores more pages (e.g., `Data Quality Analysis` → `Quality · Statistical Analysis`) instead of spamming duplicate rows on reruns.
- **Sidebar Preview:** Displays recent analyses right below the Google profile card (`filename`, date such as `22 Dec 2026`, `rows · columns · analysis type`) with a **View all history** button.
- **Full `My History` Page:**
  - Aggregate stat cards: **Saved analyses**, **Unique files**, **Latest analysis**, **Avg quality score**.
  - Search by CSV filename or analysis type.
  - Expandable report viewer with missing-by-column table, column summary snapshot, raw JSON viewer, **Download Saved Report (JSON)**, per-entry **Delete**, and **Clear all** (with confirmation popover).
  - History persists safely in SQLite after logging out and returns when signing back in with the same Google account.

### 2.10 Feedback Portal & Admin Dashboard

- **Visitor Feedback Portal** (bottom of every analysis/landing page): Runs as an isolated `@st.fragment` so submissions do not reload the entire page. Includes input validation and a 30-second cooldown timer. Saves submissions to `feedback.db`.
- **Admin Feedback Dashboard** (password-protected via `ADMIN_PASSWORD` in `.streamlit/secrets.toml`):
  - Constant-time password comparison (`hmac.compare_digest`) with brute-force protection (5 wrong attempts lock sign-in for 60 seconds).
  - KPI stat cards (**Total feedback**, **Today**, **Last 7 days**, **Awaiting review**).
  - Search, status filter (`All`, `New`, `Reviewed`), sort (`Newest first`, `Oldest first`, `Name A–Z`), date-range popover, and refresh control.
  - Paginated styled inbox table, multi-select actions (**Mark reviewed**, **Mark new**, **Delete** with confirmation), full-text card viewer, and **Export CSV**.

### 2.11 About Page

- Banner with app version and release date.
- Comprehensive **Key features** grid accurately listing all 10 current modules (including `25` interactive chart types, Guest Mode & Google Sign-In, and My Analytics History).
- 4-step **How it works** guide.
- **Built with** tech-stack badges (`Python`, `Streamlit`, `pandas`, `NumPy`, `Matplotlib`, `Plotly`, `WordCloud`, `SQLite`, `Google OAuth (Authlib)`).
- **Creator** profile card displaying Vetriivel PM's portrait photo (`creator.jpg`), role, purpose statement, version, release date, email, GitHub, and LinkedIn links.

---

## 3. Design & UI Updates

### 3.1 Theme-Adaptive Color System

Designed to preserve high contrast in both **Light** and **Dark** Streamlit themes using CSS custom properties:

- **Primary Accent (`--dd-accent`):** Deep Teal `#0f766e`
- **Secondary Accent (`--dd-accent-2`):** Steel Blue `#3b6a8f`
- **Table & Brand Dark (`--dd-table-head`):** Navy Slate `#14213d`
- **Status Accents:** Green (Excellent / Reviewed), Amber (Needs attention / New), Red (Poor)
- Translucent grey surfaces (`--dd-surface`, `--dd-border`, `--dd-tint`) automatically adapt to the active theme; body text inherits Streamlit's theme color for readability.

### 3.2 Typography & Iconography

- **Display & Headings:** `Source Serif 4` (Georgia fallback) for titles, section headers, KPI values, and creator name.
- **Body & UI Labels:** `IBM Plex Sans` (system-ui fallback).
- **Icons:** Bootstrap Icons (loaded in custom CSS) inside cards/tables and Streamlit Material Symbols (`:material/...:`) on native navigation items and buttons.

### 3.3 Branding & Replaced Creator Photo

- **App Logo (`logo.png`):** Used as the browser-tab icon, intro splash animation (plays once per browser session with animated rings and smooth fly-to-sidebar transition), hero header logo, and sidebar brand mark. Gracefully falls back to `🔎` if missing.
- **Creator Photo (`creator.jpg`):** Replaced the initial `"V"` monogram avatar in the **About → Creator** card with Vetriivel PM's portrait photo:
  - Cropped and resized to a centered `512×512` JPEG with clean headroom.
  - Loaded via cached base64 helper `creator_photo_data_uri()` for crisp retina display.
  - Styled as an `84×84` circular portrait (`.ab-avatar-img`) using `object-fit: cover`, `object-position: center top`, a teal accent border, crisp white backing, and subtle drop shadow.
  - Retains the `"V"` initial as an automatic fallback if `creator.jpg` is absent.

### 3.4 Layout & Visual Polish

- **Custom Sidebar:** Brand header → bordered navigation panel with active navy-highlighted item (showing `My History` only when signed in) → CSV data source uploaders → **Account** card (**Continue with Google** or profile + **Sign out**) → **My Analytics History** preview cards → creator credit card and version badge.
- **Hero Header:** Gradient-bordered card with animated vertical bar-chart graphic and drifting SVG wave line.
- **Ambient Background:** Subtle drifting grid overlay with radial mask (respects `prefers-reduced-motion`).
- **Interactive Motion:** Hover lift transitions on metric cards, feature cards, history items, account card, expanders, and buttons.
- **Responsive Design:** Adjusted padding, logo size, heading scale, and grid wrapping for narrow/mobile screens.
- **Theme-Aware Charts:** Matplotlib figures and Plotly charts read `st.context.theme.type` so backgrounds remain transparent and axis/text colors stay legible in both Light and Dark modes.

---

## 4. Technical Details & Workflow

### 4.1 Project Structure

```text
Project-Data_Detective/
├── WEB.py                        # Main Streamlit application (UI, analytics, auth, DBs)
├── logo.png                      # App logo (tab icon, intro animation, header, sidebar)
├── favicon.png                   # App favicon asset
├── creator.jpg                   # Cropped creator portrait for About page (512x512)
├── requirements.txt              # Python dependencies (includes streamlit[auth])
├── .gitignore                    # Excludes secrets.toml, feedback.db*, history.db*, .env
├── README.md                     # Concise quick-start README
├── DOCUMENTATION.md              # Full project documentation (this file)
├── vercel.json                   # Static hosting header config (for optional landing page)
├── assets/
│   ├── app.js                    # Static landing-page JS companion
│   └── styles.css                # Static landing-page CSS companion
├── Datasets/                     # Sample CSV datasets for testing & demos
│   ├── COVID19_Death_Reports_Shortened.csv
│   ├── COVID19_Death_Reports_Shortened_null.csv
│   ├── sample_old.csv
│   └── sample_new.csv
├── .streamlit/
│   ├── secrets.toml              # Local secrets (gitignored — never commit)
│   └── secrets.toml.example      # Safe placeholder template for secrets configuration
├── feedback.db                   # Auto-created SQLite DB for feedback (gitignored)
└── history.db                    # Auto-created SQLite DB for user history (gitignored)
```

### 4.2 Technology Stack

- **Language & Runtime:** Python 3.10+ (tested on Python 3.12)
- **Web Framework:** Streamlit (`1.67.0` with `streamlit[auth]` extra)
- **Authentication:** Google OAuth 2.0 / OpenID Connect via `Authlib`
- **Data Processing:** `pandas`, `NumPy`
- **Visualization:** `Plotly`, `Matplotlib`, `WordCloud`
- **Imaging:** `Pillow` (logo and creator portrait processing)
- **Persistence:** `SQLite3` (`feedback.db` & `history.db`)

### 4.3 Application & Auth Workflow

```mermaid
flowchart TD
    A["User Opens Data Detective"] --> B{"Signed in with Google?"}
    B -- "No (Guest Mode)" --> C["Full CSV Analytics & Cleaning"]
    C --> D["No Personal History Saved"]
    B -- "Yes (OIDC Verified)" --> E["Extract Google sub ID, Name, Email, Picture"]
    E --> F["Show Profile & My Analytics History in Sidebar"]
    F --> G["User Uploads CSV / Compares Datasets"]
    G --> H["Compute SHA-256 File Fingerprint"]
    H --> I["Save / Enrich Metadata & JSON Report in history.db"]
    I --> J["View, Search, Download, or Delete on My History Page"]
    F --> K["Sign Out"]
    K --> L["Clear Session State (history.db Remains Intact)"]
```

### 4.4 Database Schemas

#### `history.db` — Table: `analysis_history`

Strictly scoped by `user_id` (`google:<sub>`) on every query (`SELECT`, `UPDATE`, `DELETE`). Raw CSV rows are never stored.

| Column             | Type                       | Description                                                                           |
| ------------------ | -------------------------- | ------------------------------------------------------------------------------------- |
| `id`               | `INTEGER PK AUTOINCREMENT` | Unique history entry ID                                                               |
| `user_id`          | `TEXT NOT NULL`            | Unique Google Account ID (`google:<sub>`)                                             |
| `user_email`       | `TEXT`                     | User email (stored for reference)                                                     |
| `user_name`        | `TEXT`                     | User display name                                                                     |
| `file_hash`        | `TEXT`                     | 20-char SHA-256 fingerprint for session deduplication                                 |
| `filename`         | `TEXT NOT NULL`            | Uploaded CSV filename (or `old.csv vs new.csv`)                                       |
| `row_count`        | `INTEGER NOT NULL`         | Dataset row count                                                                     |
| `column_count`     | `INTEGER NOT NULL`         | Dataset column count                                                                  |
| `missing_cells`    | `INTEGER`                  | Total missing cell count                                                              |
| `duplicate_rows`   | `INTEGER`                  | Total duplicate row count                                                             |
| `quality_score`    | `REAL`                     | 0–100 computed data quality score                                                     |
| `analysis_type`    | `TEXT NOT NULL`            | E.g., `Data Quality Analysis`, `Quality · Statistical Analysis`, `Dataset Comparison` |
| `analysis_summary` | `TEXT`                     | Compact human-readable summary string                                                 |
| `report_json`      | `TEXT NOT NULL`            | Generated report JSON (metadata & column summaries only)                              |
| `analyzed_at`      | `TEXT NOT NULL`            | Timestamp (`%Y-%m-%d %H:%M:%S`)                                                       |

Indexed on `(user_id, analyzed_at DESC, id DESC)`.

#### `feedback.db` — Table: `feedback`

| Column         | Type                         | Description                                |
| -------------- | ---------------------------- | ------------------------------------------ |
| `id`           | `INTEGER PK AUTOINCREMENT`   | Feedback entry ID                          |
| `name`         | `TEXT NOT NULL`              | Visitor name                               |
| `feedback`     | `TEXT NOT NULL`              | Feedback message                           |
| `submitted_at` | `TEXT NOT NULL`              | Submission timestamp (`%Y-%m-%d %H:%M:%S`) |
| `is_reviewed`  | `INTEGER NOT NULL DEFAULT 0` | Review status (`0` = New, `1` = Reviewed)  |

Indexed on `(submitted_at)`.

### 4.5 Security & Privacy Safeguards

- **No Hardcoded Credentials:** All secrets live in `.streamlit/secrets.toml` (gitignored); placeholder detection prevents launching OAuth with example values.
- **Per-User Data Isolation:** Every SQLite query against `analysis_history` filters by `user_id = ?`; one Google account cannot read, modify, or delete another account's records.
- **Privacy-First History:** Only dataset metadata, column summaries, quality scores, and generated reports are persisted—never raw CSV contents.
- **SQL Injection Protection:** All SQLite queries use parameterized placeholders (`?`) and escape `LIKE` wildcards (`%`, `_`, `\`).
- **XSS Protection:** All user-supplied text, filenames, CSV headers/cells, and OAuth profile fields are escaped via `html.escape()`. Profile picture URLs must begin with `https://` or fall back to an initial avatar.
- **Admin Brute-Force Protection:** Uses `hmac.compare_digest` and locks login for 60 seconds after 5 failed attempts.

### 4.6 Deployment Notes

- **Streamlit Community Cloud / Render / Railway (Recommended):** Deploy `WEB.py` as the entrypoint and paste your `.streamlit/secrets.toml` contents into the host's **Secrets** settings. Update `redirect_uri` to `https://<your-app-url>/oauth2callback` and register that exact URI in Google Cloud Console → **Authorized redirect URIs**.
  - _Note:_ Ephemeral filesystems (like Streamlit Community Cloud) reset local SQLite files (`feedback.db`, `history.db`) on app restart. Use a persistent disk/VPS or hosted database for permanent production storage.
- **Netlify / Vercel:** Because Streamlit requires a long-running Python backend server, `WEB.py` cannot be hosted directly on Netlify or Vercel (those platforms only serve static sites like the companion `assets/` landing files).

---

## 5. How to Use

### 5.1 Setup & Installation

1. **Install dependencies:**

   ```bash
   python -m pip install -r requirements.txt
   ```

   _(Installs `streamlit[auth]` including `Authlib`, plus `pandas`, `numpy`, `matplotlib`, `plotly`, `Pillow`, and `wordcloud`.)_

2. **Configure secrets (`.streamlit/secrets.toml`):**  
   Copy `.streamlit/secrets.toml.example` into `.streamlit/secrets.toml` and fill in your values:

   ```toml
   ADMIN_PASSWORD = "choose-a-strong-password"

   [auth]
   redirect_uri = "http://localhost:8501/oauth2callback"
   cookie_secret = "REPLACE_WITH_LONG_RANDOM_SECRET"

   [auth.google]
   client_id = "YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com"
   client_secret = "YOUR_GOOGLE_CLIENT_SECRET"
   server_metadata_url = "https://accounts.google.com/.well-known/openid-configuration"
   ```

   - Generate `cookie_secret` with:
     ```bash
     python -c "import secrets; print(secrets.token_urlsafe(32))"
     ```
   - In [Google Cloud Console](https://console.cloud.google.com/apis/credentials), create an **OAuth 2.0 Client ID (Web application)** and add `http://localhost:8501/oauth2callback` (plus your deployed URL callback) under **Authorized redirect URIs**.

3. **Run the app:**
   ```bash
   python -m streamlit run WEB.py
   ```
   Open `http://localhost:8501` in your browser.

---

### 5.2 Step-by-Step User Guide

#### Option A — Guest Mode (No Login Required)

1. Open the app in your browser.
2. In the sidebar under **DATA SOURCES**, click **Upload CSV Dataset** and select any `.csv` file (try the samples in `Datasets/`).
3. Use any page in the **NAVIGATION** panel to inspect, visualize, clean, compare, and export your data.
4. No personal history is stored.

#### Option B — Google Sign-In (With Personal Analytics History)

1. In the sidebar under **ACCOUNT**, click **Continue with Google**.
2. Choose your Google account and authorize sign-in.
3. Your profile card (name, email, picture) and **My Analytics History** section appear in the sidebar.
4. Upload any CSV—Data Detective automatically saves a summary and downloadable JSON report to your private history.
5. Click **View all history** (or select **My History** in the sidebar) to:
   - View stats (saved analyses, unique files, latest analysis, average quality score).
   - Search past analyses by filename or analysis type.
   - Expand any record to inspect missing values, column summaries, and raw JSON.
   - Download past JSON reports, delete individual entries, or clear all history.
6. Click **Sign out** when finished—your history stays safely stored and reappears the next time you sign in with the same Google account.

#### Navigating the Pages

1. **Dashboard:** Review overall metrics, 0–100 Data Quality Score, column-type breakdown, missing values chart, and first 10 rows.
2. **Data Explorer:** Search columns, sort rows, paginate through the full table, and inspect column metadata and statistical summaries.
3. **Quality Inspector:** Examine missing-value percentages, duplicate rows, and constant columns.
4. **Anomaly Detection:** Pick any numeric column to view IQR thresholds, outlier rows, and a box plot.
5. **Visual Analytics:** Pick a chart family (Comparison, Trends, Distribution, Relationship, Part-to-Whole, Flow & Special), choose one of the 25 chart types, select columns, and interact with the chart (hover, zoom, double-click to reset).
6. **Clean & Export:** Toggle cleaning rules, verify before/after metrics, preview cleaned rows, download **Cleaned CSV** or **JSON Report**, and (when signed in) click **Save Cleaning Summary to My History**.
7. **Dataset Comparison:** Upload a second CSV in the sidebar under **Upload second CSV for comparison**, pick a unique ID column, review new/deleted/modified records, and download JSON or CSV comparison reports.
8. **My History** _(signed-in users)_: Browse, search, inspect, download, and manage saved analysis reports.
9. **About:** View app overview, full feature list, workflow steps, technology stack, and creator details.
10. **Feedback & Admin Feedback:** Visitors submit feedback using the form at the bottom of the app; admins open **Admin Feedback**, sign in with `ADMIN_PASSWORD`, and search, filter, mark reviewed/new, delete, or export feedback as CSV.

---

### 5.3 Quick Troubleshooting

- **Clicking "Continue with Google" opens a setup dialog:** Verify `Authlib` is installed (`python -m pip install "streamlit[auth]"`) and that `.streamlit/secrets.toml` contains valid `[auth]` and `[auth.google]` values with no placeholder strings.
- **Google OAuth `redirect_uri_mismatch` error:** Ensure the `redirect_uri` in `.streamlit/secrets.toml` matches **exactly** (including `http://` vs `https://`, port, and `/oauth2callback`) with an entry in Google Cloud Console's **Authorized redirect URIs**.
- **Admin Feedback page says "no password is set":** Add `ADMIN_PASSWORD = "your-password"` at the top level of `.streamlit/secrets.toml`.
- **Word Cloud chart shows an install hint:** Run `python -m pip install wordcloud`.
- **Local database files missing on GitHub:** Expected—`secrets.toml`, `feedback.db`, and `history.db` are intentionally listed in `.gitignore` for privacy and security.

---

_Documentation for Data Detective v2.2 (December 2026)._
