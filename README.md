# 🍪 Gerry's Baking Lab — GitHub Actions Crash Course

A scientific record of chocolate chip cookie experiments — and your introduction to **GitHub Actions**.

---

## What is this repo?

In science, reproducibility depends on rigorous record-keeping. Every experiment gets logged: the hypothesis, the materials, the method, the results, and the conclusions. No lab notebook, no science.

This repository is a **digital lab notebook** for baking experiments. Every session is recorded as a structured Markdown file in the `logs/` folder. But there's a twist: the notebook has an automated quality control system built with **GitHub Actions** — and you're about to interact with it.

---

## Part 1 — Your assignment

**Add your own baking session log to this repository.**

You don't need to understand how the automation works yet. Just follow the steps below and pay attention to what happens. The goal is to *experience* GitHub Actions as a contributor before we talk about how to write one.

---

### Step 1 — Fork and clone the repository

1. Go to **https://github.com/gerryatitesm/gerrys-baking-lab** and click **Fork** (top-right) to create your own copy.
2. Clone your fork to your computer:

```bash
git clone https://github.com/YOUR-USERNAME/gerrys-baking-lab.git
cd gerrys-baking-lab
```

---

### Step 2 — Create your session log

Create a new file inside the `logs/` folder. Name it following this convention:

```
logs/session-YYYY-MM-DD.md
```

For example: `logs/session-2026-06-10.md`

Your file **must** include a YAML frontmatter block at the top (between the `---` markers) with these six fields:

```yaml
---
session_id: "2026-06-10-001"
date: "2026-06-10"
baker: "Your Name"
hypothesis: "One sentence describing what you expect and why"
temperature: "375°F / 190°C"
duration: "11 minutes"
---
```

Below the frontmatter, your file **must** contain these four sections (exact spelling matters):

```markdown
## Ingredients

## Procedure

## Observed Results

## Conclusions
```

Fill each section with your own experiment. Look at the existing files in `logs/` for examples — `session-2026-05-28.md` is a good reference.

> **No oven required.** You can invent a hypothetical experiment, adapt an existing session, or describe a baking session you've done in the past. The content is the vehicle; the process is the lesson.

---

### Step 3 — Commit your file

Stage and commit your new log file. Your commit message **must** follow this format:

```
<type>: <short description>
```

Allowed types:

| Type    | When to use                                   |
|---------|-----------------------------------------------|
| `log:`  | Submitting a new baking session               |
| `amend:`| Correcting or updating an existing session    |
| `docs:` | Updating README or other documentation        |
| `chore:`| Workflow or configuration maintenance         |

Example:

```bash
git add logs/session-2026-06-10.md
git commit -m "log: add oat flour experiment 2026-06-10"
```

> If your commit message doesn't match the format, the automated check will fail and explain why. That's intentional — fix it and try again.

---

### Step 4 — Open a Pull Request

Push your branch and open a Pull Request against **https://github.com/gerryatitesm/gerrys-baking-lab** (the original, not your fork):

```bash
git push origin main
```

Then go to your fork on GitHub, click **"Contribute" → "Open pull request"**.

---

### Step 5 — Watch GitHub Actions run

Once you open the PR, look for the **checks** section near the bottom of the PR page. You will see a workflow named **"Validate Pull Request"** running automatically. It will check:

1. ✅ **Commit message format** — does it match `type: description`?
2. ✅ **Exactly one log file added** — is only one file in `logs/` being added?
3. ✅ **Filename convention** — does the filename follow `session-YYYY-MM-DD.md`?
4. ✅ **Log file structure** — are all required frontmatter fields and sections present?

If any check fails, click **"Details"** next to it. Read the error message. Fix the issue in your file, commit, and push again — the checks will re-run automatically.

When all four checks pass, the PR is ready to merge.

---

### Step 6 — Watch the site update

After the instructor merges your PR, observe the **"Deploy Baking Lab Pages"** workflow run automatically. Within ~30 seconds, the lab's public page will have a new row for your session.

The site is published at:

```
https://gerryatitesm.github.io/gerrys-baking-lab/
```

---

## How this works (the big picture)

```mermaid
flowchart TD
    A([You open a PR]) --> B[GitHub Actions runs validate-pr.yml]
    B --> C{All checks pass?}
    C -- "❌ A check fails" --> D[Workflow exits with an error]
    D --> E[You fix the issue and push]
    E --> B
    C -- "✅ All checks pass" --> F[PR is ready to merge]
    F --> G([Instructor merges PR])
    G --> H[GitHub Actions runs deploy-pages.yml]
    H --> I["scripts/generate_index.py runs on GitHub's servers"]
    I --> J["Reads all logs/*.md files\nWrites a new docs/index.html\nCommits it back to the repo"]
    J --> K([🌐 GitHub Pages serves the updated site])
```

---

## Repository structure

```mermaid
flowchart LR
    root["📁 gerrys-baking-lab/"]
    root --> gh["📁 .github/"]
    gh --> wf["📁 workflows/"]
    wf --> val["📄 validate-pr.yml\n← quality checks run on every pull request"]
    wf --> dep["📄 deploy-pages.yml\n← site regeneration runs on every merge to main"]
    root --> logs["📁 logs/"]
    logs --> ses["📄 session-YYYY-MM-DD.md\n← one file per baking session"]
    root --> docs["📁 docs/"]
    docs --> idx["📄 index.html\n← auto-generated session index; served by GitHub Pages"]
    root --> scripts["📁 scripts/"]
    scripts --> gen["📄 generate_index.py\n← builds the HTML table from all log files"]
    root --> rm["📄 README.md\n← this file"]
```

---

## Setting up GitHub Pages (instructor)

1. Go to **Settings → Pages** in your repository.
2. Under **Source**, select **Deploy from a branch**.
3. Choose branch: `main`, folder: `/docs`.
4. Click **Save**.

The site will be live at `https://gerryatitesm.github.io/gerrys-baking-lab/` within a minute.

---

## Glossary

| Term | Definition |
|---|---|
| **Workflow** | An automated process defined in a `.yml` file inside `.github/workflows/`. |
| **Trigger** | The event that causes a workflow to run (e.g. `pull_request`, `push`). |
| **Job** | A group of steps that run together on the same virtual machine. |
| **Step** | A single task inside a job — either a shell command (`run:`) or a pre-built action (`uses:`). |
| **Runner** | The virtual machine GitHub provides to execute your workflow. |
| **Action** | A reusable, pre-built step you can reference with `uses:` (e.g. `actions/checkout@v4`). |
| **GITHUB_TOKEN** | An automatic credential GitHub injects into every workflow run. Used for read/write access to the repo. |
| **Context expression** | A `${{ ... }}` placeholder that GitHub fills in at runtime (e.g. `${{ github.repository }}`). |

---

## Appendix — Git commands reference

### Remotes

`origin` is your fork/copy; `upstream` is the original source repo.

```bash
git remote -v                                          # list remotes
git remote add upstream git@github.com:OWNER/REPO.git # add upstream (one-time)
git remote remove upstream                             # remove it
```

### Fetching and syncing with upstream

```bash
git fetch upstream                          # download new commits (nothing applied yet)
git log HEAD..upstream/main --oneline       # preview what's new
```

### Merge vs. rebase

**Merge** — creates a merge commit:
```bash
git fetch upstream && git merge upstream/main
```

**Rebase** — replays your commits on top, linear history:
```bash
git fetch upstream && git rebase upstream/main
```

> Prefer `rebase` for personal branches; use `merge` for combining finished features.

### Amending commits

```bash
git commit --amend -m "chore: better message"   # rewrite message
git commit --amend --no-edit                     # add staged files, keep message
git push origin main --force                     # required after amending a pushed commit
```

> Only amend commits that haven't been merged into a shared branch.

### Handling diverged branches

```bash
git pull --rebase      # recommended — keeps history linear
git pull --no-rebase   # creates a merge commit instead
```

Resolving rebase conflicts:
```bash
git add <file>          # after fixing conflicts
git rebase --continue   # resume
git rebase --abort      # give up and go back
```

---

# Part 2 — Deploying your own app with GitHub Actions

In Part 1 you triggered workflows someone else wrote. In Part 2 you write your own — from scratch, inside your own repository.

You'll automate the deployment of your `cryptotrading` app (your Bitcoin price dashboard from the previous course) so that every push to `main` fetches fresh Bitcoin data and publishes an updated static site to **GitHub Pages**.

No external services. No accounts. Everything stays inside GitHub.

---

## What you'll build

A workflow that runs `scripts/generate_static.py` on GitHub's servers. That script calls the CoinGecko API, bakes the data into a complete HTML file, and commits the result to `docs/`. GitHub Pages then serves it automatically.

```mermaid
flowchart TD
    A([You push to main]) --> B[GitHub Actions runs deploy.yml]
    B --> C[pip install requests]
    C --> D[scripts/generate_static.py runs]
    D --> E[Fetches 30-day BTC data from CoinGecko]
    E --> F["Writes docs/index.html\nwith data baked in"]
    F --> G[Commits and pushes docs/index.html]
    G --> H([🌐 GitHub Pages serves the dashboard])
```

This is the same pattern you saw in Part 1: a Python script runs on the runner, produces a file, and that file gets committed back to the repo. The only new element is that the script calls an external API before writing.

---

## Repository structure for Part 2

By the end of this section your `cryptotrading` repo will look like this:

```mermaid
flowchart LR
    root["📁 cryptotrading/"]
    root --> gh["📁 .github/"]
    gh --> wf["📁 workflows/"]
    wf --> dep["📄 deploy.yml\n← runs on every push to main"]
    root --> scripts["📁 scripts/"]
    scripts --> gen["📄 generate_static.py\n← fetches data and writes index.html"]
    root --> docs["📁 docs/"]
    docs --> idx["📄 index.html\n← auto-generated; served by GitHub Pages"]
    root --> app["📄 app.py\n← original FastAPI app (kept as reference)"]
    root --> req["📄 requirements.txt"]
    root --> gi["📄 .gitignore"]
```

---

## Step 1 — Add `requirements.txt` and `.gitignore`

These two files must exist before anything else.

**`requirements.txt`** — lists the Python packages your app depends on:

```
fastapi
uvicorn
requests
```

**`.gitignore`** — prevents your virtual environment and cache from being committed:

```
venv/
__pycache__/
*.pyc
.env
```

Create both files at the root of your `cryptotrading` repo, then commit them:

```bash
git add requirements.txt .gitignore
git commit -m "chore: add requirements and gitignore"
git push
```

---

## Step 2 — Create `scripts/generate_static.py`

Create a `scripts/` folder at the root of your repo. Inside it, create `generate_static.py` with the following content:

```python
#!/usr/bin/env python3
import json
import os
from datetime import datetime, timezone

import requests

COINGECKO_URL = (
    "https://api.coingecko.com/api/v3/coins/bitcoin/market_chart"
    "?vs_currency=usd&days=30&interval=daily"
)

OUTPUT_DIR  = "docs"
OUTPUT_FILE = os.path.join(OUTPUT_DIR, "index.html")


def fetch_bitcoin_data():
    print("Fetching Bitcoin data from CoinGecko...")
    response = requests.get(
        COINGECKO_URL,
        headers={"accept": "application/json"},
        timeout=15,
    )
    response.raise_for_status()

    raw = response.json()
    formatted = []
    for timestamp_ms, price in raw.get("prices", []):
        dt = datetime.fromtimestamp(timestamp_ms / 1000, tz=timezone.utc)
        formatted.append({"date": dt.strftime("%b %d"), "price": round(price, 2)})

    print(f"  Fetched {len(formatted)} data points.")
    return formatted


def build_html(data):
    data_json    = json.dumps(data)
    generated_at = datetime.now(tz=timezone.utc).strftime("%Y-%m-%d %H:%M UTC")
    # Returns a complete HTML page — see the full version in scripts/generate_static.py
    # The key line is: const BITCOIN_DATA = {data_json};
    # This bakes the fetched data directly into the page so no runtime fetch is needed.
    ...


def main():
    os.makedirs(OUTPUT_DIR, exist_ok=True)   # creates docs/ if it doesn't exist
    print(f"Output directory ready: {OUTPUT_DIR}/")

    data = fetch_bitcoin_data()
    html = build_html(data)

    with open(OUTPUT_FILE, "w", encoding="utf-8") as fh:
        fh.write(html)

    print(f"Written to {OUTPUT_FILE} ({len(html):,} bytes).")


if __name__ == "__main__":
    main()
```

> The full `build_html()` implementation is provided in the `scripts/generate_static.py` file in this course repository. Copy it as-is — the HTML template is adapted from your existing `app.py`.

**Test it locally before continuing:**

```bash
pip install requests
python3 scripts/generate_static.py
```

You should see:
```
📁  Output directory ready: docs/
Fetching Bitcoin data from CoinGecko...
  ✅  Fetched 31 data points.
✅  Written to docs/index.html (9,842 bytes).
```

Open `docs/index.html` in your browser to verify the chart renders correctly.

```bash
git add scripts/generate_static.py
git commit -m "chore: add static site generator script"
git push
```

---

## Step 3 — Create `.github/workflows/deploy.yml`

Create the folder `.github/workflows/` at the root of your repo. Inside it, create `deploy.yml`:

```yaml
name: Deploy Bitcoin Dashboard

on:
  push:
    branches:
      - main
    paths:
      - "app.py"
      - "scripts/generate_static.py"
      - ".github/workflows/deploy.yml"

permissions:
  contents: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: pip install requests

      - name: Generate docs/index.html
        run: python3 scripts/generate_static.py

      - name: Commit and push updated index.html
        run: |
          git config user.name  "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"

          git add docs/index.html

          if git diff --cached --quiet; then
            echo "docs/index.html is already up to date — nothing to commit."
          else
            git commit -m "chore: regenerate index.html [skip ci]"
            git push
            echo "✅  docs/index.html updated and pushed to main."
          fi
```

```bash
git add .github/workflows/deploy.yml
git commit -m "chore: add deploy workflow"
git push
```

---

## Step 4 — Enable GitHub Pages

Before your site can go live, you need to tell GitHub to serve the `docs/` folder.

1. Go to your `cryptotrading` repository on GitHub.
2. Click **Settings** (top navigation bar of the repo).
3. In the left sidebar, click **Pages**.
4. Under **Source**, select **Deploy from a branch**.
5. Set **Branch** to `main` and **Folder** to `/docs`.
6. Click **Save**.

GitHub Pages will be live at:
```
https://YOUR-USERNAME.github.io/cryptotrading/
```

> If the Pages section shows "Your site is ready to be published" immediately, that's normal — it will go live once the first `docs/index.html` is committed (which happens in the next step).

---

## Step 5 — Watch it run

The push you made in Step 3 already triggered the workflow. To watch it:

1. Go to your `cryptotrading` repo on GitHub → **Actions** tab.
2. Click **Deploy Bitcoin Dashboard** → click the running (or most recent) job.
3. Expand each step to see its output. The **Generate docs/index.html** step will show the CoinGecko fetch happening live on GitHub's servers.
4. Once all steps pass, go to the **Code** tab — you will see a new commit from `github-actions[bot]` that added `docs/index.html`.
5. Wait ~30 seconds, then open your GitHub Pages URL. Your dashboard is live.

From now on, every push to `main` that touches `app.py`, the script, or the workflow re-runs the pipeline and refreshes the price data.

---

## How the pipeline works

```mermaid
flowchart LR
    A["app.py\n(HTML template source)"] --> B["scripts/generate_static.py"]
    C["CoinGecko API\n(live BTC data)"] --> B
    B --> D["docs/index.html\n(baked output)"]
    D --> E["GitHub Pages\n(serves the file)"]
```

`generate_static.py` is the bridge between your app's design (the HTML/chart in `app.py`) and the live data source (CoinGecko). It runs on GitHub's servers — not on your machine — every time you push.

---

## Key concepts introduced in Part 2

| Concept | Where you used it |
|---|---|
| `on: push` with `paths:` | Triggers only on meaningful changes; prevents infinite loops |
| `permissions: contents: write` | Lets the workflow commit files back to the repo |
| `actions/setup-python@v5` | Installs a pinned Python version on the runner |
| `pip install` in a `run:` step | Installs dependencies directly on the runner |
| Calling an external API from CI | `generate_static.py` fetches from CoinGecko at build time |
| Baking data into a static file | Data embedded as a JS constant — no server needed at runtime |
| Bot commit with `[skip ci]` | Prevents the committed output from re-triggering the workflow |
| GitHub Pages from `/docs` | Serves the generated HTML directly from the repository |
