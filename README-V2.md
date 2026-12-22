# Data Detective

An intelligent CSV investigation workspace built with Python and Streamlit. Upload a dataset and Data Detective checks it for missing values, duplicates, and outliers, scores its quality, draws interactive charts, compares dataset versions, and helps you clean and export the result.

Use everything freely in **Guest Mode**, or optionally sign in with **Google OAuth** to maintain a private, per-account **My Analytics History**—saving only metadata, summaries, and downloadable JSON reports (never raw CSV files).

---

## Features

- **Dashboard**: Total rows, columns, missing cells, duplicate rows, column-type breakdown, missing values chart, and a 0–100 data quality score.
- **Data Explorer**: Search columns, sort rows safely across mixed types, paginate through previews, and review per-column type, missing count, unique count, and summary statistics.
- **Quality Inspector**: Missing values by column (with percentages), duplicate records, and constant columns.
- **Anomaly Detection**: Numerical outliers detected with the IQR method, threshold metrics, filtered outlier table, and theme-aware box plots.
- **Visual Analytics**: **25 interactive chart types** across 6 families that adapt automatically to the columns in your file.
- **Clean & Export**: Remove duplicates, fill missing numbers with the median and text with the mode, preview changes, and download a cleaned CSV and JSON report.
- **Dataset Comparison**: Compare an old and a new CSV by unique ID column to view new, deleted, and modified records, with JSON and CSV report exports.
- **Guest Mode & Google Sign-In**: Full access without logging in (no history saved), or optional Google OAuth 2.0 (OIDC) sign-in showing your name, email, and profile picture with one-click sign-out.
- **My Analytics History**: Private per-Google-account history (isolated by Google `sub` ID) with sidebar preview cards, stats, search, report viewer, JSON download, delete, and clear-all options. Survives logout and never stores raw CSV rows.
- **Feedback & Admin**: Visitors submit feedback stored in SQLite. A password-protected admin dashboard lets you search, filter, sort, review, delete, and export entries.
- **About**: Complete overview, updated feature list, tech stack, and creator card featuring the creator portrait.

### Chart Types (25 Total)

| Family | Count | Charts |
| --- | :---: | --- |
| Comparison | 5 | Bar Chart, Column Chart, Grouped Bar, Stacked Bar, Radar Chart |
| Trends | 3 | Line Chart, Area Chart, Candlestick |
| Distribution | 4 | Histogram, Box Plot, Violin Plot, KDE Plot |
| Relationship | 4 | Scatter Plot, Bubble Chart, Correlation Heatmap, Pair Plot |
| Part-to-Whole | 5 | Pie Chart, Donut Chart, Treemap, Sunburst, Waterfall |
| Flow & Special | 4 | Funnel, Sankey, Choropleth Map, Word Cloud |

---

## Getting Started

### Requirements

- Python 3.10 or newer (tested on Python 3.12)
- Packages listed in `requirements.txt` (`streamlit[auth]`, `pandas`, `numpy`, `matplotlib`, `plotly`, `Pillow`, `wordcloud`)

### Install

```bash
git clone https://github.com/Vetriivel-Data/Data-Detective.git
cd Data-Detective
python -m pip install -r requirements.txt
```

### Run

```bash
python -m streamlit run WEB.py
```

The app opens at `http://localhost:8501`. Upload a CSV from the sidebar to begin (sample datasets are available in `Datasets/`).

---

## Configuration (Secrets)

Create `.streamlit/secrets.toml` (you can copy from `.streamlit/secrets.toml.example`):

```toml
# Admin feedback page password
ADMIN_PASSWORD = "choose-a-strong-password"

# Optional Google OAuth 2.0 (OIDC) for My Analytics History
[auth]
redirect_uri = "http://localhost:8501/oauth2callback"
cookie_secret = "REPLACE_WITH_LONG_RANDOM_SECRET"

[auth.google]
client_id = "YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com"
client_secret = "YOUR_GOOGLE_CLIENT_SECRET"
server_metadata_url = "https://accounts.google.com/.well-known/openid-configuration"
```

### Google OAuth Setup
1. Open [Google Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials) and create an **OAuth 2.0 Client ID** (`Web application`).
2. Add Authorized redirect URIs:
   - Local: `http://localhost:8501/oauth2callback`
   - Production: `https://<your-deployed-app-url>/oauth2callback`
3. Generate a strong `cookie_secret`:
   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(32))"
   ```
4. Paste `client_id`, `client_secret`, and `cookie_secret` into `.streamlit/secrets.toml`.

> **Security:** Never commit `.streamlit/secrets.toml`, `feedback.db`, or `history.db`. All three are listed in `.gitignore`.

### Admin Feedback Page
Open **Admin Feedback** in the sidebar and sign in with `ADMIN_PASSWORD`. After 5 failed attempts, sign-in locks for 60 seconds.

---

## Local Databases

Both SQLite databases are created automatically next to `WEB.py` on first use:
- **`feedback.db`** — Stores visitor feedback and review status.
- **`history.db`** — Stores per-Google-account analysis metadata, quality metrics, summaries, and generated JSON reports (no raw CSV data).

---

## Optional Brand Assets

- **`logo.png`** — Used as the browser tab icon, intro splash animation, header logo, and sidebar brand icon (falls back to `🔎`).
- **`creator.jpg`** — Displayed as the circular avatar in the **About → Creator** card (falls back to the creator's initial `V`).

---

## Project Structure

```text
Project-Data_Detective/
├── WEB.py                       # Main Streamlit application
├── logo.png                     # App logo
├── favicon.png                  # Favicon asset
├── creator.jpg                  # Creator portrait for About page
├── requirements.txt             # Python dependencies (includes streamlit[auth])
├── .gitignore                   # Ignores secrets and local SQLite DBs
├── README.md                    # Original v1 README
├── README-V2.md                 # Updated v2.2 README (this file)
├── DOCUMENTATION.md             # Full detailed project documentation
├── Datasets/                    # Sample CSV files for testing
├── assets/                      # Static landing-page CSS & JS companion
├── vercel.json                  # Headers config for static landing assets
├── .streamlit/
│   ├── secrets.toml             # Local secrets (gitignored)
│   └── secrets.toml.example     # Placeholder secrets template
├── feedback.db                  # Auto-created feedback SQLite DB (gitignored)
└── history.db                   # Auto-created history SQLite DB (gitignored)
```

---

## Customising

Edit the `CREATOR` dictionary near the top of `WEB.py`. The sidebar credit card, version badge, and About page all read from it.

---

## Deployment Notes

- **Streamlit Community Cloud / Render / Railway**: Set the main file path to `WEB.py`, paste the contents of `.streamlit/secrets.toml` into your host's **Secrets** settings, and update `redirect_uri` (both in secrets and in Google Cloud Console) to `https://<your-app-url>/oauth2callback`.
- **Storage Persistence**: Hosts with ephemeral filesystems (such as Streamlit Community Cloud) reset local SQLite files (`feedback.db` and `history.db`) on restart. For permanent storage, deploy on a server with persistent disk or switch to a hosted database.
- **Netlify / Vercel**: Not supported for `WEB.py`, because Streamlit requires a long-running Python backend server.

---

## Built With

Python, Streamlit, pandas, NumPy, Matplotlib, Plotly, WordCloud, Pillow, SQLite, and Google OAuth 2.0 (Authlib).

## Author

Created by **Vetriivel PM**  
- GitHub: [Vetriivel-Data](https://github.com/Vetriivel-Data)  
- LinkedIn: [vetriivel-pm-71666b409](https://www.linkedin.com/in/vetriivel-pm-71666b409)  
- Email: `vetriivel.pm.2027@rkmwshomr.org`
