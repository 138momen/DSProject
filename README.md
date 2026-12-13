# Does bad weather delay departures?

CS414: Introduction to Data Science, semester project, Track 2 (Weather & Flight Delays).

## Research question

Does adverse weather at the origin airport during the scheduled departure hour significantly increase 15+ minute departure delay rates and delay duration?

**Scope:** departures from ATL, ORD, DEN, JFK and SFO in January and July of 2024 and 2025. From these we take a random sample of 40,000 flights (`random_state=42`).

**Adverse weather** is any of: precipitation of 0.5 mm or more in the previous hour, any snowfall, wind gusts of 50 km/h or more, visibility under 3 miles, or a thunderstorm / freezing report.

## Data sources and licences

| Source | Used for | URL | Licence / terms |
|---|---|---|---|
| BTS Reporting Carrier On-Time Performance (monthly zip) | flights, delays, cancellations | https://transtats.bts.gov/PREZIP/ | US government work, public domain: https://www.usa.gov/government-works |
| Open-Meteo Historical Weather API (JSON) | hourly rain, snow, gusts and other weather | https://open-meteo.com/en/docs/historical-weather-api | Data CC BY 4.0, free API for non-commercial use. Weather data by [Open-Meteo.com](https://open-meteo.com/) |
| Iowa Environmental Mesonet, ASOS/METAR (CSV) | visibility, thunderstorms, station readings with real gaps | https://mesonet.agron.iastate.edu/request/download.phtml | Public domain, attribution appreciated: https://mesonet.agron.iastate.edu/disclaimer.php |

No API keys are needed.

## How to run

Use a 64-bit Python 3.11 to 3.14.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebook.ipynb  # then: Kernel > Restart Kernel and Run All Cells
```

- **First run:** needs internet. It downloads the raw files into `data/raw/` (expect roughly 100 MB or more, mostly the four BTS zips).
- **Later runs:** fully offline, because existing files are never downloaded again.
- **If a download fails:** wait a few minutes and run again. Files already saved are kept.
- **If `pip install` starts compiling pandas and fails** (for example a `vswhere.exe` or meson error), your Python version is not supported. Check `python --version`; on Windows you can pick one with `py -3.12 -m venv .venv`.
- Keep `data/raw/` in the submission ZIP, never edit it, and leave `.venv` out.

## Folder layout

```text
cs414-flight-delays-weather/
├── README.md
├── requirements.txt
├── notebook.ipynb
├── report.pdf          (written by the team)
├── data/raw/           (exactly as fetched)
└── data/processed/     (produced by the notebook)
```

## Files the notebook produces in data/processed

| File | Content |
|---|---|
| `flights_weather.csv` | sampled flights merged with weather |
| `weather_hourly.csv` | one row per airport-hour, with imputation flags |
| `data_audit.csv` | rows, columns, types and missing counts, before and after cleaning |
| `provenance.csv`, `fetch_log.csv` | file fingerprints and download times |
| `results.csv`, `results_effects.csv`, `results_correlations.csv` | headline numbers |

## AI assistance

Code cells are marked `# AI-assisted`. Details are in the AI-Use Log in the report appendix.
