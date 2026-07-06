# Rolling

A prompt box that generates real videos, powered by the HeyGen Video Agent API. Type a prompt, hit Roll, and the agent scripts, casts a presenter, and renders a downloadable MP4.

## Local development

npm install
cp .env.example .env.local   # then paste your HeyGen key into .env.local
npm run dev

## Deploying to Vercel

1. Push this project to a Git repo (or deploy directly with `vercel`).
2. In Vercel: Project → Settings → Environment Variables, add HEYGEN_API_KEY.
3. Redeploy — env var changes only take effect on the next deployment.
