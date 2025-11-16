# 🗓️ Conference Calendars

A public, open repository that stores machine-readable conference events and automatically publishes iCalendar (`.ics`) feeds by year and by tag.

All data is managed via Git. Event updates are contributed through pull requests, validated automatically, and processed by a GitHub Action that rebuilds the iCal feeds.

---

## 🚀 Goals

- Provide a **single source of truth** for conference calendars.  
- Maintain **versioned JSON data** with full change history.  
- Build **deterministic iCal feeds** grouped by year and topic tag.  
- Ensure **data quality and transparency** through validation and review.  
- Offer **open access** for developers, researchers, and event aggregators.

---

## 📂 Repository Structure

```
conference-calendars/
├─ data/
│  ├─ events/                 # One JSON file per event
│  ├─ schema/                 # JSON schema for validation
│  ├─ sources/                # Optional metadata or snapshots
│  └─ tags/                   # Registry of allowed tags
├─ scripts/
│  ├─ validate.py             # Schema and data validation
│  ├─ build_ics.py            # Compile tag/year-based iCal feeds
│  └─ utils.py
├─ public/
│  └─ ical/                   # Generated .ics files
│     ├─ all.ics
│     ├─ by-year/
│     └─ by-tag/
├─ .github/
│  └─ workflows/
│     └─ validate-and-build.yml
└─ LICENSE
```

---

## 🧠 How It Works

1. Contributors or automated scripts add or update event JSON files in `data/events/`.  
2. Pull requests trigger schema validation and tag checks.  
3. On merge to `main`, the GitHub Action runs a build step that compiles `.ics` feeds into `public/ical/`.  
4. The feeds are versioned and published for public use.

---

## 📄 Event File Example

```json
{
  "uid": "tms-2025-orlando",
  "title": "TMS 2025 Annual Meeting & Exhibition",
  "start": "2025-03-23T09:00:00",
  "end": "2025-03-27T17:00:00",
  "timezone": "America/New_York",
  "location": {
    "venue": "Orlando World Center Marriott",
    "city": "Orlando",
    "region": "FL",
    "country": "US"
  },
  "tags": ["metallurgy", "materials", "nfm"],
  "organizer": { "name": "TMS", "url": "https://www.tms.org/" },
  "urls": { "homepage": "https://www.tms.org/portal/Meetings___Events/TMS2025" },
  "status": "confirmed",
  "updated_at": "2025-11-16T08:05:00Z"
}
```

---

## 🧰 GitHub Actions

The workflow `.github/workflows/validate-and-build.yml` handles:

- Schema validation and linting on every pull request.  
- Automated generation of `.ics` feeds after merging to `main`.  
- Committing updated calendar files back into `public/ical/`.

---

## 📅 iCal Feeds

| Type | Path | Example |
|------|------|----------|
| **All events** | `public/ical/all.ics` | Combined master feed |
| **By year** | `public/ical/by-year/2025.ics` | Year-specific events |
| **By tag** | `public/ical/by-tag/ai.ics` | Topic-specific events |

These feeds can be subscribed to in most calendar applications (Google Calendar, Outlook, Apple Calendar, etc.).

---

## 🧾 Validation Rules

- Each event must follow the structure in `data/schema/event.schema.json`.  
- Tags must exist in `data/tags/index.json`.  
- `start` must occur before `end`.  
- Timestamps must be ISO 8601.  
- Pull requests failing validation are automatically rejected.

---

## 🧑‍💻 Contributing

1. Fork this repository or create a new branch.  
2. Add or update JSON files in `data/events/<year>/<quarter>/`.  
3. Run local validation:

   ```bash
   python scripts/validate.py
   ```

4. Commit and open a pull request with a descriptive title.  
5. Once merged, iCal feeds will update automatically.

---

## ⚖️ License

This project is licensed under the **MIT License**.  
See the [LICENSE](LICENSE) file for full details.

---

## ⚠️ Disclaimer

All data in this repository is provided **“AS IS”** without warranty of any kind.  
Conference information may be inaccurate, incomplete, or outdated.  
Always verify event details with official organizers before making travel or registration decisions.  
The maintainers assume **no liability** for errors, omissions, or any consequences resulting from use of this data.

---

© 2025 Werner Liemberger — MIT License
