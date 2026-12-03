# Ford GTBC · Dishwashing and kitchen hygiene, Chennai

Static client dashboard by InfinityBox (no build step). Private: client data, to be hosted behind the client login before any link goes to Ford or Compass.

- `index.html` the page: Service record, Escalations and Monthly reviews tabs. Loads `portal-login.js` with `data-site="ford-gtbc"`.
- `data/daily.json` one row per day: cleaning photo updates, areas cleaned, issues raised
- `data/photos.json` before-and-after, training and issue photos (max 800 px)
- `data/log.json` dated log of trainings, checklists, equipment, client visits and audits
- `data/escalations.json` issues raised by Ford, Compass and audits, with response and status
- `data/mbr.json` Monthly Business Reviews, one entry per month (add a new entry and its slides/PDF under `mbr/YYYY-MM/`)
- `data/meta.json` last updated time

Sources: the "InfinityBox Service Implementation - Ford" and Ford internal WhatsApp groups, and Vinay Parameshappa's monthly MBR. Reviewed by Vinay (Dec 2026).
