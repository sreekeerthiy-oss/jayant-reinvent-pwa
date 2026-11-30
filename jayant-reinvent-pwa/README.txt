Jayant · re:Invent 2026 - offline app (PWA)

DEPLOY: upload the WHOLE unzipped folder (index.html, sw.js, manifest.webmanifest, icons/) to Vercel or Netlify.
Not index.html alone: sw.js is what makes it open with no signal. Keep the link private (it holds contact names).

PHONE (Android, Chrome): open the link once online, then Chrome menu > Install app. After that it opens offline.

UPDATE: rebuild, run package_pwa.py with a new --version, redeploy. Close and reopen the app twice.

DATA: marks, people met and card photos stay on the phone. Each night share the report, CSV and card photos from the Report tab.
