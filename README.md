# MockMate

Practice interviews with an AI interviewer and get structured feedback.

**Live demo:** https://mockmate-ruby.vercel.app/

## What it does

- Runs mock interview sessions and provides AI-generated feedback.
- Supports realtime speech transcription.
- Scores resumes and summarizes interview performance.

## Repository layout

- `client/` — web application
- `server/` — API and interview logic

## Run locally

1. Install Node.js, then clone this repository.
2. In `server/`, run `npm install`, copy `.env.example` to `.env`, fill in the required values, and run `npm run dev`.
3. In a second terminal, install and start the client using the scripts in `client/package.json`.
4. Keep real credentials in local or hosted environment settings. Never commit `.env`.

## Security and demo limits

The hosted demo is public. Do not enter real personal, resume, or interview data. Treat AI feedback as practice guidance, not a hiring decision. API credentials belong in the server's deployment environment, never in browser code or source control.

## Next improvements

Document the client setup command, add automated tests for the transcription and feedback flows, and add rate limits and sign-in before handling private user data.
