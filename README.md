# Internship Automation Bot 🚀

A Python-based automation bot that scrapes internship opportunities from multiple company career pages, applies smart filters (role + location), stores results in Google Sheets, and sends Telegram alerts for new opportunities.

Built using **Selenium**, **Google Sheets API**, and **Telegram Bot API**.

---

## ✨ Features

- 🔍 Scrapes internships from real company career pages (JS-heavy sites)
- 🎯 Filters by role:
  - Data Science
  - Software Engineer
  - Software Developer
- 📍 Filters by location:
  - Hyderabad
  - Bengaluru / Bangalore
  - Mumbai
  - Delhi
  - Noida
- 📊 Automatically updates a Google Sheet
- 🔔 Sends Telegram alerts only for **new internships**
- 🔁 Deduplication (no repeated entries)
- 🕒 Can be scheduled to run automatically using cron (Linux)

---

## 🛠 Tech Stack

- Python 3.10+
- Selenium + ChromeDriver
- Google Sheets API
- Telegram Bot API
- Headless Chrome

---

## 📂 Project Structure

├── internship_bot.py
├── service_account.json # (NOT committed, local only)
├── .gitignore
├── README.md
├── requirements.txt


---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repository
```bash
git clone https://github.com/LaveUI/internship-automation-bot.git
cd internship-automation-bot

### Create and activate virtual environment

python3 -m venv .venv
source .venv/bin/activate

### Requirements

pip install -r requirements.txt
or
uv add -r requirements.txt


### Setup bot for personal use

Get Chat / Group ID

Send a message to your bot (or Telegram group)

Open:

https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates


Copy chat.id


export TELEGRAM_BOT_TOKEN="your_bot_token"
export TELEGRAM_CHAT_ID="your_chat_or_group_id"

#copy and paste this on terminal


#run this script

python internship_bot.py


# README

````markdown name=README.md
# Internship Monitor Bot

A Python automation project that discovers internship openings from company career portals, filters them for relevant roles and Indian locations, stores new listings in Google Sheets, and sends Telegram notifications.

Built with Selenium, Google Sheets API, and Telegram Bot API.

## Interview Overview

This project demonstrates practical experience with:

- Browser automation and JavaScript-heavy websites
- Web scraping and HTML analysis
- API integration
- Environment-based secret management
- Deduplication and state tracking
- Error isolation and batch processing
- Scheduled automation
- Third-party service authentication
- ETL-style data processing

**Primary use case:** Automatically monitor multiple career portals for relevant internships without manually checking websites.

## Features

- Monitors multiple company career portals
- Runs Chrome in headless mode
- Filters internships by:
  - Role: software engineering, software development, data science, machine learning
  - Location: India, Bengaluru, Hyderabad, Mumbai, Delhi, Pune, Chennai, and more
- Restricts discovered links to known job domains
- Blocks social media, policy, and informational URLs
- Limits the number of links checked per company
- Detects duplicate listings using existing Google Sheets rows
- Sends Telegram alerts only for newly discovered internships
- Records each listing with company, date, link, and application status
- Continues monitoring other companies if one company fails

## Architecture

```text
list.csv
   │
   ▼
Load company career portal URLs
   │
   ▼
Launch Selenium Chrome browser
   │
   ├── Visit each career portal
   ├── Extract links
   ├── Filter blocked and invalid domains
   ├── Visit candidate job pages
   └── Validate role, internship, and location keywords
   │
   ▼
Collect valid internship links
   │
   ▼
Compare links with Google Sheets
   │
   ├── New link ──► Add to Google Sheets
   │                └──► Send Telegram alert
   │
   └── Existing link ──► Skip
```

## Tech Stack

- Python 3.8+
- Selenium
- Chrome and ChromeDriver
- Beautiful Soup
- Pandas
- Google Sheets API with `gspread`
- OAuth 2.0 service account authentication
- Telegram Bot API
- Requests
- PyYAML
- `uv` or `pip`

## Project Structure

```text
.
├── internship_bot.py        # Main automation and scraping workflow
├── list.csv                 # Companies and career portal URLs
├── pyproject.toml           # Python project and dependency configuration
├── uv.lock                  # Locked dependency versions
├── README.md                # Project documentation
├── .gitignore
└── automation.egg-info/     # Generated Python package metadata
```

The following file is required locally but must not be committed:

```text
service_account.json       # Google service account credentials
```

## Google Sheets Setup

1. Create a Google Cloud project.
2. Enable the Google Sheets API and Google Drive API.
3. Create a service account.
4. Download the service account JSON key.
5. Save it as `service_account.json` in the project root.
6. Create a spreadsheet named `Internship Tracker`.
7. Share it with the service account email.
8. Add this header row to the first sheet:

| Company | Position | Location | Link | Date Added | Status |
|---|---|---|---|---|---|
| Amazon | Internship | N/A | URL | YYYY-MM-DD | Not Applied |

The bot reads the fourth column as the unique listing link and adds new rows when links do not already exist.

## Telegram Setup

1. Create a Telegram bot using [BotFather](https://t.me/BotFather).
2. Copy the bot token.
3. Start a chat with the bot or add it to a group.
4. Send a message to the chat or group.
5. Open:

```text
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates
```

6. Find the `chat.id` value in the JSON response.
7. Export both values:

```bash
export TELEGRAM_BOT_TOKEN="your_bot_token"
export TELEGRAM_CHAT_ID="your_chat_or_group_id"
```

## Installation

### Using uv

```bash
git clone https://github.com/LaveUI/internship-monitor-bot.git
cd internship-monitor-bot

uv sync
uv run python internship_bot.py
```

### Using pip

```bash
git clone https://github.com/LaveUI/internship-monitor-bot.git
cd internship-monitor-bot

python3 -m venv .venv
source .venv/bin/activate
pip install -e .
python internship_bot.py
```

On Windows:

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -e .
python internship_bot.py
```

Chrome must be installed locally. ChromeDriver is managed automatically through `webdriver-manager`.

## Adding Companies

Edit `list.csv`:

```csv
Company,Career Portal URL
Amazon,https://www.amazon.jobs/en/search?base_query=intern
Google,https://careers.google.com/jobs/results/?employment_type=INTERN
Microsoft,https://jobs.careers.microsoft.com/global/en/search?q=intern
```

The URL should point to a company-specific internship search or career listing page.

## Running Automatically

### Linux cron

Open the crontab:

```bash
crontab -e
```

Run the bot every 6 hours:

```cron
0 */6 * * * cd /absolute/path/to/internship-monitor-bot && /absolute/path/to/.venv/bin/python internship_bot.py >> bot.log 2>&1
```

Ensure environment variables and paths are available in the scheduled environment.

## Core Workflow

The `run_bot()` function:

1. Loads company and career portal data from `list.csv`
2. Starts a monitoring cycle for each company
3. Launches Selenium in headless Chrome
4. Collects links from the portal
5. Filters invalid and blocked URLs
6. Visits candidate links
7. Validates page content against role, location, and internship keywords
8. Compares valid links with Google Sheets
9. Appends new listings
10. Sends Telegram alerts
11. Continues processing if a company raises an exception

## Technical Considerations

### Deduplication

Google Sheets is used as persistent state:

```python
existing_links = set(row[3] for row in existing[1:])
```

The bot compares discovered URLs against the fourth column and only processes links that do not already exist.

### Search Limits

The monitor limits:

- Total links considered per company: 30
- Valid internship results: 10

These limits reduce runtime and help prevent unnecessary page loads.

### Filtering Strategy

Candidate URLs must:

- Belong to an approved job domain
- Contain a relevant URL keyword such as `job`, `intern`, `opening`, or `position`
- Not be a social media or informational URL
- Not contain search, filter, pagination, or category parameters
- Contain India or Indian-city keywords
- Contain a supported role keyword
- Contain an internship or student keyword

## Security

Do not commit:

- `service_account.json`
- Telegram bot tokens
- Chat IDs
- Personal credentials
- API keys

Store credentials using environment variables or a secret manager. The `.gitignore` file should include credential files.

## Known Limitations

- Uses fixed keyword matching instead of NLP or semantic analysis
- Uses website HTML text, so layout and JavaScript changes can affect results
- Supports only a predefined set of career domains
- Uses delays and fixed link limits rather than a queue or distributed scheduler
- Does not store structured job title or location fields reliably
- Google Sheets credentials are initialized when the module loads
- Exceptions in Selenium page validation are silently skipped
- Telegram delivery failures are not checked
- The bot does not maintain a persistent browser session or retry queue
- The approved-domain whitelist may require updates for new companies

## Possible Improvements

- Add a modular scraper for each career portal
- Replace Selenium-only monitoring with API scraping where available
- Use browser-independent HTTP and JavaScript rendering fallbacks
- Store results in PostgreSQL or SQLite
- Add unit and integration tests
- Introduce structured logging
- Add retry and exponential backoff
- Use a task queue and scheduler
- Parse full job titles, locations, salaries, and deadlines
- Implement semantic relevance scoring
- Add Docker support
- Add CI/CD with GitHub Actions
- Send alerts for application deadlines or status changes
- Use Google Sheets credentials without loading them at import time
- Add duplicate detection using normalized URLs or job IDs
- Export an application tracking dashboard

## Interview Questions You Can Answer

Be prepared to discuss:

- Why Selenium was used instead of traditional HTTP scraping
- How the bot identifies valid internship listings
- How deduplication works
- How credentials are protected
- How Google Sheets API authentication works
- How Telegram alerts are delivered
- How the bot handles JavaScript-rendered pages
- How company-specific failures affect the overall run
- How the keyword filtering system can produce false positives
- How this system would scale to hundreds of companies
- How concurrency could improve performance
- How to make the architecture more modular
- How to test Selenium automation reliably
- How to detect that a site structure or bot selection strategy changed
- How the bot could be deployed in a production environment
- How notifications and database writes could be made resilient
- How Docker and CI/CD would be introduced

## Future Production Architecture

```text
Scheduler
   ├──► Job queue
   │      ├──► Selenium workers
   │      ├──► HTTP/API workers
   │      └──► Parsing workers
   │
   ├──► PostgreSQL for persistent state
   ├──► Redis for deduplication and caching
   ├──► S3 or object storage for snapshots
   ├──► Telegram notification worker
   └──► Monitoring and structured logs
```

## Disclaimer

Always review and comply with a website's terms of service, robots.txt policy, and applicable data-access restrictions. Use a reasonable request rate and avoid creating unnecessary load.
````
