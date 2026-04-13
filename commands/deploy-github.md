Deploy this Vite + React project to GitHub Pages and return the live URL.

Follow these steps exactly, in order:

## Step 1 — Verify prerequisites

Run:
```bash
gh auth status
```
If not authenticated, stop and tell the user to run `gh auth login` first.

## Step 2 — Get GitHub username

Run:
```bash
gh api user --jq '.login'
```
Save the result as `$GH_USER`.

## Step 3 — Initialize git (if needed)

Check if a `.git` directory exists in the project root (`claude_code_treasure_game-initial/`).
If not, run:
```bash
git init
git add .
git commit -m "Initial commit"
```

If git is already initialized, make sure all changes are committed:
```bash
git add .
git commit -m "Prepare for deployment" 2>/dev/null || true
```

## Step 4 — Create GitHub repo (if it doesn't exist)

The repo name should be `treasure-game`. Run:
```bash
gh repo create treasure-game --public --source=. --remote=origin --push 2>/dev/null || git push -u origin main 2>/dev/null || git push -u origin master
```

If the repo already exists, just make sure the remote is set and push:
```bash
git remote get-url origin 2>/dev/null || gh repo create treasure-game --public --source=. --remote=origin --push
git push -u origin HEAD
```

## Step 5 — Configure Vite base path for GitHub Pages

Edit `vite.config.ts` to add `base: '/treasure-game/'` inside `defineConfig`. Find the existing `build:` block and add `base` before it at the top level of the config object. The result should have:
```ts
export default defineConfig({
  base: '/treasure-game/',
  plugins: [...],
  ...
})
```

## Step 6 — Build the project

Run from the project root:
```bash
npm run build
```

Confirm the `build/` directory was created and contains an `index.html`.

## Step 7 — Deploy build/ to gh-pages branch

Run these commands to push the `build/` folder as the `gh-pages` branch:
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

## Step 8 — Enable GitHub Pages

Run:
```bash
gh api repos/$GH_USER/treasure-game/pages \
  --method POST \
  -f source[branch]=gh-pages \
  -f source[path]="/" 2>/dev/null || \
gh api repos/$GH_USER/treasure-game/pages \
  --method PUT \
  -f source[branch]=gh-pages \
  -f source[path]="/"
```

## Step 9 — Report the live URL

Tell the user:
- **GitHub repo:** `https://github.com/$GH_USER/treasure-game`
- **Live site (available in ~1 minute):** `https://$GH_USER.github.io/treasure-game/`

Note: GitHub Pages takes up to 60 seconds to go live after the first deploy. If the URL shows a 404 initially, wait a moment and refresh.
