# Cold Weather Concrete Planner

A single-file web app that walks through the cold weather concreting recommendations of ACI 306R for a specific job site and pour date, then saves the resulting workflow directions as a PDF.

## Use

1. Download `ColdWeatherConcretePlanner.html` and open it in Edge or Chrome (an internet connection is needed for the forecast).
2. Enter the job site (city, ZIP code, or latitude/longitude) and the pour date. Suggestions appear as you type.
3. Review the forecast and whether cold weather procedures apply.
4. Answer the questions about section size, exposure, site conditions, mix, delivery temperature and protection.
5. Click **Save as PDF** on the last screen and choose "Save as PDF" in the print dialog.

## What it does

- Pulls an hourly and daily forecast from [Open-Meteo](https://open-meteo.com/) (no account or API key) for the protection window.
- Applies the ACI 306R trigger: air at or below 40°F (5°C) during the protection period, or at or below 50°F (10°C) for more than half of any 24 hours.
- Calculates the minimum placed temperature, strength target and 24-hour cool-down limit from your answers.
- Flags problems (frozen subgrade, delivered temperature too low, calcium chloride with embedded metal, unvented heaters, no strength verification) as action items.
- Produces a printable checklist, reference table and temperature log.

Answers are kept in your browser's local storage only. Nothing is sent anywhere except the location and forecast lookups.

## Disclaimer

This is a planning aid, not engineering advice. The table values and thresholds were written from recall of ACI 306R and have not been verified against the standard. Confirm them against the current edition of ACI 306R, ACI 301 and the project specifications, which govern where they differ.
