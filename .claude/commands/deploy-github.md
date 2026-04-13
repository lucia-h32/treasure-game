Deploy this Vite + React project to GitHub Pages and return the live URL.

> Project details: Vite build output is `build/`, base path is already set to `/treasure-game/` in `vite.config.ts`. Run all commands from the `claude_code_treasure_game-initial/` directory.

Follow these steps exactly, in order:

## Step 1 — Verify GitHub CLI is available

Run:
```bash
gh auth status
```
If the command is not found, stop and tell the user:
> `gh` (GitHub CLI) is not installed. Please install it from https://cli.github.com/ and then run `gh auth login`.

## Step 1b — Authenticate if needed

If `gh auth status` shows you are not logged in, run:
```bash
gh auth login
```
Follow the prompts to authenticate (select GitHub.com → HTTPS → Login with a web browser). Wait for authentication to complete before continuing.

## Step 2 — Get GitHub username

Run:
```bash
gh api user --jq '.login'
```
Save the result as `$GH_USER`. Use it in every subsequent step.

## Step 3 — Initialize git (if needed)

Check if a `.git` directory exists in `claude_code_treasure_game-initial/`.

If not, run:
```bash
git init
git add .
git commit -m "Initial commit"
```

If git is already initialized, commit any uncommitted changes:
```bash
git add .
git commit -m "Prepare for deployment" 2>/dev/null || true
```

## Step 4 — Create or connect the GitHub remote repo

Run:
```bash
gh repo create treasure-game --public --source=. --remote=origin --push 2>/dev/null \
  || git push -u origin HEAD 2>/dev/null \
  || (git remote get-url origin 2>/dev/null && git push -u origin HEAD)
```

If the remote already exists but origin is not set:
```bash
git remote add origin "https://github.com/$GH_USER/treasure-game.git"
git push -u origin HEAD
```

## Step 5 — Build the project

Run from the `claude_code_treasure_game-initial/` directory:
```bash
npm run build
```

Verify that `build/index.html` exists after the build. If the build fails, stop and report the error to the user.

## Step 6 — Deploy `build/` to the `gh-pages` branch

Run:
```bash
cd build
git init
git add .
git commit -m "Deploy to GitHub Pages"
git branch -M gh-pages
git remote add origin "https://github.com/$GH_USER/treasure-game.git"
git push --force origin gh-pages
cd ..
```

## Step 7 — Enable GitHub Pages (point to gh-pages branch)

Run:
```bash
gh api "repos/$GH_USER/treasure-game/pages" \
  --method POST \
  -f "source[branch]=gh-pages" \
  -f "source[path]=/" 2>/dev/null \
|| gh api "repos/$GH_USER/treasure-game/pages" \
  --method PUT \
  -f "source[branch]=gh-pages" \
  -f "source[path]=/"
```

If both fail (e.g. Pages already enabled), that's fine — continue.

## Step 8 — Report the live URL

Tell the user:
- **GitHub repo:** `https://github.com/$GH_USER/treasure-game`
- **Live site (ready in ~1 minute):** `https://$GH_USER.github.io/treasure-game/`

Note: GitHub Pages can take up to 60 seconds to go live after the first deploy. If the URL shows a 404, wait a moment and refresh.
