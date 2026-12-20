![Scholarship OS](banner.svg)

# Scholarship OS

**An offline Arabic scholarship matcher and application tracker: 12 scholarships verified against official sources, matched to a student profile with an explainable score, then tracked save-to-apply with document checklists.**

![Scholarship OS demo preview](docs/screenshot.svg)

*Demo preview using the built-in synthetic sample profile; scores and counts are from a real run of the engine.*

## What it does

- Matches a student profile (nationality, target degree, field, GPA, IELTS, age, work years) against 12 scholarships and returns an eligibility verdict, a score out of 100, the reasons for the score, and — when ineligible — the exact blockers.
- Shows each scholarship's real cycle status (open / upcoming / closed), deadline or official deadline note, funding type, required documents, and official source link.
- Save-to-apply tracker: save matched scholarships, move them through `saved → preparing → submitted → result`, and tick off document checklists per application.
- Ships as both a Python CLI engine and a single-file Arabic HTML app with the same logic (a test proves the two agree), both fully offline.

## The problem

Scholarship information is scattered across official sites in several languages, deadlines move every cycle, and students discover too late that they were ineligible (wrong degree level, GPA, IELTS, age, or nationality) or that the cycle already closed. Generic scholarship search sites list thousands of stale entries; what a student actually needs is a short, verified list matched to *their* profile, with the blockers stated plainly and a tracker that keeps documents and deadlines in one place.

## How it works

1. **Verified dataset** (`data/scholarships.json`) — 12 scholarships (Chevening, Fulbright Egypt, DAAD EPOS, Erasmus Mundus, MEXT, Türkiye Bursları, Eiffel, CSC, Australia Awards, NL Scholarship, CGRS D, GKS), each with status, deadline/deadline note, eligibility rules, documents, and official source URL. At last verification (2026-12-20): **5 open, 2 upcoming, 5 closed**.
2. **Eligibility check** (`engine.py`) — hard blockers first: degree level, nationality, field, minimum GPA, IELTS, age limits, work experience, passed deadline. Any blocker means ineligible, with the reason spelled out.
3. **Explainable scoring** — eligible matches score from a base of 50, plus field fit, GPA margin, IELTS margin, and time left before the deadline, capped at 100, each component with a written reason.
4. **Save-to-apply tracker** — saved applications get a document checklist generated from the scholarship's requirements, a status pipeline, duplicate protection, and a deadline-sorted report. State persists locally (JSON file for the CLI, `localStorage` for the HTML app).
5. **Two front ends, one logic** — `engine.py` (CLI) and `index.html` (Arabic UI) implement the same matching; `tests/test_html.js` runs the HTML logic headlessly and asserts it matches the engine.

## Quick start

No dependencies — Python 3 standard library only; Node only if you want to run the HTML test.

```bash
# synthetic sample profile: match, save top 3, show tracker report
python3 engine.py demo

# full ranked match for the sample profile (or --profile your-profile.json)
python3 engine.py match

# tracker commands
python3 engine.py save chevening
python3 engine.py status chevening preparing
python3 engine.py report

# tests
python3 -m unittest tests.test_engine -v
node tests/test_html.js

# or just open index.html in a browser (works offline)
```

## Example output

Real run of `python3 engine.py demo` with the built-in synthetic profile (Egyptian, master's, engineering, GPA 3.4, IELTS 7.0, age 26, 3 work years):

```text
بروفايل مثال: 10 منحة مؤهلة من 12
- Chinese Government Scholarship (CSC): preparing | الموعد 2027-01-10 (باقي 21 يوم) | مستندات 0/5
- DAAD EPOS: saved | مفتوحة حسب الكورس ... | مستندات 0/5
- MEXT Scholarship: saved | ... الدورة القادمة غير معلنة | مستندات 0/4
```

Top matches from `python3 engine.py match`: **CSC 75/100** (open, deadline 2027-01-10), **DAAD EPOS 65/100** (open), **Eiffel 65/100** (open, deadline 2027-01-06). Note the honest detail the tool surfaces: eligibility and cycle status are separate — 10 of 12 match the sample profile, but only 5 of those are currently open; the rest are shown with their closed/upcoming status and official note instead of being hidden or oversold.

## Features

- 12 scholarships verified against official sources, with `verified_at` date and source URL enforced by tests.
- Eligibility with named blockers — never a silent "no".
- Explainable /100 match score with per-component reasons.
- Save-to-apply pipeline (`saved → preparing → submitted → result`) with per-scholarship document checklists and duplicate protection.
- Deadline-sorted tracker report with days remaining.
- Arabic UI + CLI, fully offline, zero cost, no accounts, no API keys.

## Tech stack

Python 3 (standard library only), vanilla JS/HTML single-file app, JSON dataset. No database server, no build step.

## Tests

Verified by actually running them:

```bash
python3 -m unittest tests.test_engine -v   # Ran 8 tests ... OK
node tests/test_html.js                    # HTML OK: eligible=10/12, top=csc score=75, save-to-apply persisted
python3 engine.py demo                     # 10 eligible of 12, tracker report printed
```

**8/8 Python tests passing** (match count and score bounds, ranking order, blocker explanations, degree filter, full save-to-apply flow, duplicate/validation errors, verified-data integrity: 12 entries, official HTTPS sources, status counts 5/2/5), plus the HTML parity test above.

## Original vs ready-made

The matching engine, scoring, tracker, Arabic UI, and the verified dataset curation are original; the code uses only the Python standard library and vanilla JS. Ready-made alternatives — official programme portals (each covers one scholarship), and aggregators such as MastersPortal or ScholarshipOwl — either cover a single programme or list unverified, often stale entries with no profile-level blocker explanation and no Arabic offline tracker. The lightweight version exists because the value is the *verified shortlist + honest blockers + document tracking*, not another searchable directory; a hosted platform with accounts would add cost and privacy surface for no benefit at this scale.

## Where it sits in the portfolio

An audience product (students / scholarship offices), outside the B2B leads pipeline (GCC prospect qualification → ReachPilot list cleaning → LeadPro pipeline → JARVIS/ZA clinic follow-up). Like Side Hustle Hub, it is a free/cheap front-end product whose engine pattern — verified data, explainable scoring, status pipeline — is the same pattern the B2B kits use.

## Status (honest)

Working offline product (CLI + HTML), tests green. Pre-revenue; hosted deployment pending. Scholarship data was verified on 2026-12-20 and will age — deadlines and cycle statuses must be re-verified against the official sources before each cycle, which the dataset's `verified_at`/`source_url` fields are designed to make easy. Eligibility output is guidance, not an admissions decision.

## Privacy note

This repository contains no client data, no prospect lists, no credentials and no personal contact details. The sample profile is synthetic. Real student profiles and tracker state stay on the user's own device (local JSON / browser `localStorage`); nothing is uploaded.

---
Part of the portfolio of **Enjy Alkady** — AI operations & automation for small businesses (Egypt / GCC). More projects: https://github.com/enjyalkady1988155-design
