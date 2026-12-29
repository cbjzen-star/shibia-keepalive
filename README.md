# Shibia keepalive

Pings `https://shibia-discord-bot.onrender.com/health` every ~5 minutes so the
free Render web service does not spin down from inactivity.

- Workflow: `.github/workflows/keepalive.yml`
- Runs on GitHub's public-repo free Actions minutes.
- The workflow commits a heartbeat once a month so GitHub does not disable the
  schedule after 60 days of repository inactivity.
