# 👔 TalentGate — AI Resume Screening & Interview Booking

HR screening automation built with **n8n + Google Gemini**. Candidates apply through a hosted form with a PDF resume; the AI scores it against the vacancy rubric, writes a full scorecard into the hiring sheet, pings the recruiter — and for strong candidates **books an interview slot in Google Calendar and drafts the invitation email** automatically.

> 💼 **Available for hire** — [my Fiverr profile](https://www.fiverr.com/protrading104)

## How it works

```
Application form (name, email, LinkedIn, PDF resume)
   └─► Gemini: score vs rubric (Python 30 / DB 20 / API&Security 20 / DevOps 15 / Fintech 15)
          └─► verdict: STRONG ≥80 · CONSIDER 60-79 · REJECT <60
                ├─► Candidates sheet: full scorecard + summary + red flags + 3 interview questions
                ├─► Telegram: 🟢/🟡/🔴 recruiter notification
                └─► if STRONG: 📅 auto-book Calendar slot + ✉️ Gmail draft invitation
```

- The rubric lives in the prompt — swap the vacancy text and it screens any role.
- The AI also proposes **3 tailored interview questions** per candidate.
- Scores are deterministic JSON, validated and recomputed in code before posting.

## Repo contents

| Path | What it is |
|---|---|
| `workflows/talentgate-setup.json` | Run once — creates the Candidates spreadsheet |
| `workflows/talentgate-resume-screening.json` | The screening workflow (form trigger + manual test path) |
| `sample-data/vacancy.md` | Demo vacancy: Middle Backend Engineer (Python) @ fintech |
| `sample-data/resumes/` | 3 test resumes: strong / average / irrelevant — for a contrast demo |

## Quick start

1. Import both JSONs, attach **Google Sheets**, **Gmail**, **Google Calendar**, **Telegram**, **Google Gemini** credentials.
2. Run **Setup**, pick the created spreadsheet in "Save to candidates sheet", set your chat id and calendar.
3. Activate and open the form URL — or run **Manual test run**, which screens a sample resume from this repo.

## Stack

n8n · Google Gemini (document understanding) · n8n Forms · Google Sheets · Google Calendar · Gmail · Telegram

---
*Drowning in resumes? I build screening pipelines like this → [Hire me on Fiverr](https://www.fiverr.com/protrading104)*
