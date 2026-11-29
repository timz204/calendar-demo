# Vercel persistence setup

The app reads and saves `meetings.json` and `interview.json` through the GitHub Contents API on Vercel.

When running locally from a Git checkout, create, edit, and delete actions also commit and push the affected schedule JSON file. Commits are limited to `meetings.json` or `interview.json` so unrelated project changes are not included. Git push requires valid credentials and an upstream remote; if syncing fails, the schedule is still saved locally and the app displays a warning. Restart a locally running server after updating `server.js`, or redeploy on Vercel, before expecting the active app to use this behavior.

Add these environment variables in the Vercel project under **Settings → Environment Variables**:

- `GITHUB_REPOSITORY` = `timz204/calendar-demo`
- `GITHUB_BRANCH` = `main`
- `GITHUB_TOKEN` = a GitHub fine-grained personal access token

The token needs repository access to `timz204/calendar-demo` and **Contents: Read and write** permission.

Redeploy after saving the variables. Check `/api/storage`:

- `githubConfigured: true` means saves can commit to GitHub.
- `githubConfigured: false` means `GITHUB_TOKEN` is missing.

Never commit the token or a `.env` file containing it.
