PYTHON LAB - NETLIFY DEPLOYMENT (with backend)

Files
  index.html                    the app
  netlify/functions/api.mjs     backend: accounts, progress, feedback, admin analytics
  netlify.toml, package.json    Netlify settings and the @netlify/blobs dependency

Deploy with GitHub (recommended)
  1. Create a GitHub repository and upload ALL these files, keeping the folder structure.
  2. In Netlify: Add new site > Import an existing project > choose the repository.
  3. Build command: leave empty.  Publish directory: .   (netlify.toml already sets this)
  4. Site configuration > Environment variables > add ADMIN_PASSWORD = your admin password.
     (If you skip this the password defaults to: testsuccess)
  5. Deploy. Log in with user name admin to see the leaderboard and admin analytics.

Deploy with the Netlify CLI
  npm install
  npm i -g netlify-cli
  netlify login
  netlify deploy --prod

Note: drag-and-drop deploys do not install the backend's dependency, so use GitHub or the CLI.
Data (users, progress, feedback) is stored in Netlify Blobs. Passwords are stored hashed (scrypt).

Checking that the backend is live
  Open https://YOUR-SITE.netlify.app/api in a browser. You should see {"error":"POST only"}.
  If you see a "Page not found" page, the netlify folder was not deployed.
  If you see an error page, open Netlify > Logs > Functions to read the message.


RUNNING C / C++ PROGRAMS ON THE SERVER (Judge0)
------------------------------------------------
The topic sections that the browser engine cannot run (C structs, malloc, files, all C++ topics)
run through Judge0 when this build is deployed.

1. Choose Judge0:
   a) Trial: subscribe to "Judge0 CE" on RapidAPI (free plan = about 50 runs a day).
      JUDGE0_URL = https://judge0-ce.p.rapidapi.com
      JUDGE0_KEY = your RapidAPI key
   b) Real use: self-host Judge0 (Docker, a small VPS, see github.com/judge0/judge0).
      JUDGE0_URL = http://YOUR-SERVER:2358   (use https if you can)
      JUDGE0_KEY = your auth token (only if you enabled AUTHN_TOKEN), otherwise leave it empty.
      Self-hosted Judge0 must allow wait=true (ENABLE_WAIT_RESULT=true, the default).
2. In Netlify: Site settings > Environment variables > add JUDGE0_URL and JUDGE0_KEY. Redeploy.
3. Sign in and press Execute on a C++ topic program. Each user may run 20 programs a minute.
Without JUDGE0_URL the Execute button shows "not set up yet".


USING OnlineCompiler.io (free plan)
-----------------------------------
The server function calls https://api.onlinecompiler.io/api/run-code-sync/ with compiler gcc-15, g++-15 or python-3.14.
In Netlify > Site settings > Environment variables add:  OC_KEY = your OnlineCompiler.io API key
(JUDGE0_KEY also works as the name). Then redeploy the whole folder: BOTH index.html and netlify/functions/api.mjs.
Never put the key in index.html or any file that is committed to GitHub.
Only programs that need a real compiler call the service. Repeated identical runs are served from a cache.
