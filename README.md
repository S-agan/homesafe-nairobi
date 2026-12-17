# HomeSafe Nairobi

**An open-source AI flood warning and response copilot for Nairobi's informal settlements.**

When floods hit Mukuru kwa Njenga and kwa Reuben, residents raise the alarm with WhatsApp voice notes in Sheng, photos, and landmarks like *"behind the church near the bridge"*. There are no street addresses. County officers receive hundreds of these reports at once and cannot process them in time.

HomeSafe turns those reports into mapped, prioritised incidents and draft warnings, which **county officers review and approve**. AI never authorises a warning or a dispatch.

- **Live prototype:** https://homesafemukuru.co.ke/demo
- **Demo video:** https://www.loom.com/share/84d7356a18394088ac079a1294f8c581
- **Organisation:** [O'Motherlands Committee on Climate Action](https://omotherlands.org), Nairobi, Kenya
- **Government partner:** Nairobi City County, South Eastern Region (signed Letter of Intent)

## Status

**Early prototype, running on synthetic data.** It has not yet been tested with residents or county officers.

What exists today (web app + Android app):

- Officer incident queue and prioritisation
- Evidence review (original audio, photo, proposed location)
- Officer approval step
- Full audit trail
- 30 automated software tests passing

## How it will work

```
Resident report (WhatsApp voice/photo/text, SMS, USSD, hotline)
        │
        ▼
Speech-to-text (Whisper, fine-tuned for Sheng / Kiswahili / English)
        │
        ▼
Interpretation + landmark matching (community landmark map, PostGIS)
        │
        ▼
Duplicate grouping + urgency ranking (+ Kenya Met Department forecasts)
        │
        ▼
Draft incident record, dispatch request and warning
        │
        ▼
County officer reviews and approves  ──►  Response team + SMS/voice warnings
```

Danger options on SMS, USSD and the hotline **bypass AI entirely** and go straight to officers.

## Roadmap

| Phase | Work |
|---|---|
| 1 | Community landmark map and drainage mapping with trained youth monitors |
| 2 | Consented Sheng / Kiswahili / English emergency test set (1,300 labelled reports) |
| 3 | Sheng-adapted Whisper model; benchmark per language against non-AI baselines |
| 4 | Shadow-mode testing with officers, independent safety review |
| 5 | Live pilot in one zone, then across Mukuru kwa Njenga and kwa Reuben |

Deployment gates: ≥95% emergency recall, ≥90% field-level extraction accuracy and ≥90% operational-zone accuracy, with **each language meeting the thresholds on its own**.

## Stack

React / TypeScript · Supabase / PostgreSQL + PostGIS · Leaflet / OpenStreetMap · WhatsApp, SMS, USSD and voice gateways · GitHub Actions CI/CD

## Data and safety

- Governed by Kenya's Data Protection Act, with consent-based collection
- Raw audio and photos are deleted after 90 days unless incident-relevant
- Data is never used for policing or eviction
- Model APIs run under zero-data-retention terms; no vendor may train on resident or government data

## Licence

Grant-funded software, documentation and evaluation tools will be released under the **Apache 2.0** licence.

## Team

- **Stephen Agan**: Co-lead (O'Motherlands)
- **Charles Mulinga**: Co-lead

Contact: sagan.omotherland@gmail.com
