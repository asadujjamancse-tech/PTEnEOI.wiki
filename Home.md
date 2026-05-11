# PTE 90 Master — Wiki

> AI-powered PTE Academic + Australian PR/EOI practice platform  
> Built by [asadujjamancse-tech](https://github.com/asadujjamancse-tech)

---

## Quick Links

| | |
|---|---|
| 🚀 **Live App** | Deployed on Render |
| 📦 **Repository** | [asadujjamancse-tech/PTEnEOI](https://github.com/asadujjamancse-tech/PTEnEOI) |
| 📖 **README** | [Setup & deployment guide](../blob/main/pte-app/README.md) |
| 🏗 **Architecture** | [docs/ARCHITECTURE.md](../blob/main/pte-app/docs/ARCHITECTURE.md) |
| 🚢 **Deployment** | [docs/DEPLOYMENT.md](../blob/main/pte-app/docs/DEPLOYMENT.md) |

---

## What is this?

**PTE 90 Master** is a full-stack SaaS practice dashboard for students preparing for **PTE Academic** (Pearson Test of English) and tracking their **Australian PR / EOI** (Expression of Interest) status.

The app covers all four PTE skill zones:

| Zone | Color | Key Tasks |
|---|---|---|
| 🔵 Speaking | Cyan | Read Aloud, Repeat Sentence, Describe Image, Re-tell Lecture |
| 🟣 Writing | Purple | Write Essay, Summarize Written Text |
| 🟢 Reading | Green | R&W Fill in Blanks, Reorder Paragraph, Drop-down Fill Blanks |
| 🟡 Listening | Yellow | Write From Dictation, Summarize Spoken Text, Fill Blanks (Type) |

---

## Feature Overview

### Practice Modes
- **11 task types** matching the official PTE Academic exam format
- **Smart Dictation** — spaced repetition (SM-2 algorithm), weak-word tracker, accent cycling (AU/GB/US)
- **Rapid Fire Vocab** — 30-second streak game with 30 PTE-level vocabulary words
- **AI Essay Scorer** — Claude-powered scoring with rubric breakdown (content, grammar, vocabulary, spelling)

### Intelligence & Analytics
- **AI Weakness Detector** — analyses your score history, ranks zones weakest→strongest, gives targeted tips
- **Priority Map** — shows which tasks give the highest ROI based on official PTE score weights
- **Study Heatmap** — 15-week GitHub-style activity calendar
- **Score Tracker** — log practice sessions, view trend line chart per zone

### Retention System
- **Daily Streak + XP** — 11-level progression (Beginner → PTE 90), streak bonus XP
- **Daily Challenges** — 3 rotating tasks per day, resets at midnight, "Go →" navigation shortcut

### Cloud Storage (Supabase)
- **My Notes** — color-coded notes with tags, pin-to-top, search — saved to cloud permanently
- **Video Library** — save YouTube study videos with auto-thumbnail, zone tags, personal notes

### Navigation Sections
| Tab | Purpose |
|---|---|
| PTE Master | Main practice hub — all tasks + tools |
| Score Weights | Official PTE scoring weight reference |
| PR Dashboard | Australian PR points calculator |
| EOI Pulse | SkillSelect EOI status tracker |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 · Vite 5 · Framer Motion |
| Backend | Node.js · Express 4 |
| Database | Supabase (PostgreSQL) |
| AI | Anthropic Claude API |
| Charts | Recharts |
| Auth | Custom token auth (Express) |
| Deploy | Render (Web Service) |

---

## Project Structure (Summary)


---

## Local Setup (Quick)

```bash
git clone https://github.com/asadujjamancse-tech/PTEnEOI.git
cd PTEnEOI/pte-app
npm install
cp .env.example .env        # fill in your API keys
npm run server              # terminal 1 — Express on :3000
npm run dev                 # terminal 2 — Vite on :5173

