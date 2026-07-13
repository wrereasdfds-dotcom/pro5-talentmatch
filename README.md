# TalentMatch Lite — Junior Full-Stack Recruitment Dashboard

A small full-stack web app inspired by modern AI recruitment workflows: job requirements go in, a ranked shortlist of best-fit candidates comes out.

This project is intentionally simple and explainable for a Junior Full Stack Developer interview. It does **not** claim to use real AI. The matching is a transparent scoring algorithm built with JavaScript so the logic is easy to review and improve.

## Why this project fits Pro5.ai

Pro5.ai focuses on helping employers find vetted talent quickly through structured profiles, role requirements, candidate matching, shortlisting, vetting signals, and data-rich candidate views. TalentMatch Lite turns those ideas into a junior-friendly product feature:

- Recruiter enters a job requirement.
- Backend REST API calculates candidate match scores.
- React frontend displays a ranked top shortlist.
- Candidate cards show skills, vetting score, English level, availability, interview notes, and shortlist status.

## Tech stack

- Frontend: React + Vite
- Backend: Node.js + Express
- API style: REST
- Data layer: In-memory mock database for easy demo
- Optional database design: SQL schema included in `/database/schema.sql`
- Version control: Git-ready structure

## Features

- Job requirement form: title, skills, seniority level, timezone, English level
- Top match shortlist with explainable score
- Candidate profile cards with structured data
- Skill match percentage and reason tags
- Shortlist / remove from shortlist action using PATCH REST endpoint
- Search candidates by skill, role, or country
- Clean responsive UI
- Simple backend code, easy to explain in interview

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check API status |
| GET | `/api/candidates` | List all candidates |
| GET | `/api/candidates?search=react` | Search candidates |
| POST | `/api/match` | Return ranked candidates for a job requirement |
| PATCH | `/api/candidates/:id/shortlist` | Toggle shortlist status |

## Run locally

### 1. Start the backend

```bash
cd server
npm install
npm run dev
```

Backend runs on:

```txt
http://localhost:4000
```

### 2. Start the frontend

Open a second terminal:

```bash
cd client
npm install
npm run dev
```

Frontend runs on:

```txt
http://localhost:5173
```

## Example match request

```json
{
  "jobTitle": "Junior Full Stack Developer",
  "requiredSkills": ["React", "Node.js", "REST API", "Git"],
  "level": "Junior",
  "timezone": "EMEA",
  "englishLevel": "Professional"
}
```

## How the score works

The score is intentionally transparent:

- 60% skill overlap with the job requirements
- 20% seniority/experience fit
- 10% English communication fit
- 10% timezone/availability fit

This is not a production-grade AI model. It is a junior-level matching prototype that proves understanding of React, Node.js, REST APIs, data structures, forms, and clean UI.

## What I would improve next

- Add authentication for recruiters
- Replace in-memory data with PostgreSQL or MongoDB
- Add candidate profile upload
- Add unit tests for the matching algorithm
- Add TypeScript types
- Add pagination and filters
- Add deployment with Vercel + Render/Railway

## Interview explanation

> I built TalentMatch Lite to show that I understand the business logic behind recruitment platforms like Pro5.ai. The app lets a recruiter enter a role requirement and returns a ranked shortlist of candidates. I used React for the UI, Node/Express for the backend, REST APIs for communication, and a transparent scoring algorithm so the matching logic is easy to understand and improve. I kept the project intentionally simple because this is a junior role, but the structure can scale into a real product with a database, authentication, and more advanced scoring.
