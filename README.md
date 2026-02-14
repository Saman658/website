# Live Website — Deployment

This is a simple static site (single `index.html` + `style.css`). Two easy ways to deploy to Vercel:

1) Quick deploy using Vercel CLI

- Install Vercel CLI (requires Node.js):

```bash
npm i -g vercel
```

- From the project folder run:

```bash
vercel                # follow prompts to log in and deploy
```

This will upload the site and give you a live URL.

2) Deploy via GitHub + Vercel dashboard

- Initialize a git repo, commit, and push to GitHub:

```bash
git init
git add .
git commit -m "Initial site"
# create a GitHub repo and push
git remote add origin <your-github-repo-url>
git push -u origin main
```

- On https://vercel.com, import the GitHub repository and follow the deploy prompts. Vercel auto-detects static sites and will publish automatically on push.

Local preview

- To preview locally using Python's simple HTTP server:

```powershell
python -m http.server 8000
# then open http://localhost:8000
```

Notes

- The hero background currently uses an external Unsplash URL. To bundle an image locally, add it to the project (e.g., `assets/bg.jpg`) and update `style.css` background-image URL accordingly.
- If you want, I can initialize a Git repo here and create the first commit, or add a `vercel.json` config. Tell me which you prefer.