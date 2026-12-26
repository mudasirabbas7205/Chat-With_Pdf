# Chat with PDF — Vercel version

A single static `index.html`. Everything (PDF reading, search, chat)
runs in the visitor's browser, so Vercel only has to serve one file:
no build step, no server, no API key, no environment variables.

## Deploy with the Vercel CLI (fastest)

```bash
npm i -g vercel
cd chat-with-pdf-vercel
vercel login
vercel --prod
```

Accept the defaults when prompted (Framework Preset: Other,
Build Command: none, Output Directory: `.`). The CLI prints your
production URL, like `https://chat-with-pdf-vercel.vercel.app`.

To redeploy after editing `index.html`, run `vercel --prod` again.

## Deploy from GitHub (auto-deploys on every push)

1. Push this folder to a GitHub repository.
2. Go to vercel.com → **Add New… → Project** and import the repo.
3. Framework Preset: **Other**. Leave Build Command and Install
   Command empty, Output Directory as `.` (the repo root).
4. Click **Deploy**.

## Notes

- The Python/Streamlit version of this project cannot run on Vercel
  (Streamlit needs a long-running server). This browser version is
  the one to deploy here; deploy the Streamlit version on Streamlit
  Community Cloud, Render, or Railway instead.
- If you later add an OpenAI key for written answers, never put it in
  `index.html` — anyone could read it. Add a Vercel serverless
  function under `api/` that holds the key in an environment variable
  (Project → Settings → Environment Variables) and calls the model.
