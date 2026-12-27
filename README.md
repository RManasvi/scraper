# Airfare Daily Scraper

Automated multi-airline airfare scraping pipeline built in Python and scheduled via GitHub Actions.

## Overview
- **Airlines / Sources:** Akasa Air (`akasaair.py`), Air India Express (`airindiaexp.py`), SpiceJet (`spicejet.py`), Yatra (`yatra.py`), coordinated by `orchestrator.py`.
- **Modular Utilities (`common/`):** `routes.py` (top 24 routes), `schema.py`, `sanitize.py`, `robots.py`, `backoff.py`, `stealth.py`, `output.py`, `notify.py`.
- **Automation:** Scheduled via `.github/workflows/scraper.yml` with structured JSON outputs stored per airline.

## Setup
```bash
pip install -r requirements.txt
cp .env.example .env
python orchestrator.py
```
