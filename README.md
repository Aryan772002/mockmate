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

1. Clone this repository.
2. Install dependencies in the client and server folders.
3. Configure the server's required environment variables. Never commit a real `.env` file.
4. Start the server, then the client, using the scripts in each project folder.

## Security and demo limits

The hosted demo is public. Do not enter real personal, resume, or interview data. Treat AI feedback as practice guidance, not a hiring decision. API credentials belong in the server's deployment environment, never in browser code or source control.

## Future improvements

Add automated tests for transcription and feedback flows, document the exact local setup commands, and add rate limits and sign-in before handling private user data.
