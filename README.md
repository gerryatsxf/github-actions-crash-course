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

In Part 1 you experienced GitHub Actions as a *contributor* — you triggered workflows someone else wrote. In Part 2 you write your own.

You'll automate the deployment of your `cryptotrading` app (your Bitcoin price dashboard from the previous course) so that every push to `main` automatically redeploys it to [Render](https://render.com).

---

## What you'll build

A workflow that does one thing: whenever you push to `main`, it fires a **Render deploy hook** — a URL that tells Render to pull your latest code and restart your service.

```mermaid
flowchart TD
    A([You push to main]) --> B[GitHub Actions runs deploy.yml]
    B --> C["curl POST → Render deploy hook URL"]
    C --> D[Render pulls latest code from GitHub]
    D --> E[Render restarts your service]
    E --> F([🌐 Your live app is updated])
```

---

## Step 1 — Prepare your repository

Your `cryptotrading` repo needs two files before Render can build it.

**`requirements.txt`** — tells Render what to install:

```
fastapi
uvicorn
requests
```

**`.gitignore`** — keeps your virtual environment and cache out of git:

```
venv/
__pycache__/
*.pyc
.env
```

Commit both:

```bash
git add requirements.txt .gitignore
git commit -m "chore: add requirements and gitignore"
git push
```

---

## Step 2 — Create a Render web service

1. Go to [render.com](https://render.com) → **New → Web Service**.
2. Connect your GitHub account and select your `cryptotrading` repository.
3. Fill in the settings:

| Setting | Value |
|---|---|
| **Runtime** | Python 3 |
| **Build command** | `pip install -r requirements.txt` |
| **Start command** | `uvicorn app:app --host 0.0.0.0 --port $PORT` |
| **Instance type** | Free |

4. Click **Create Web Service**. Render will do an initial deploy.

---

## Step 3 — Copy the deploy hook URL

In your Render service dashboard: **Settings → Deploy Hook** → copy the URL.

```
https://api.render.com/deploy/srv-XXXXXXXX?key=YYYYYYYY
```

> **Keep this URL secret.** It contains an auth token in the query string. Anyone with this URL can trigger a deploy of your service.

---

## Step 4 — Store it as a GitHub secret

Never put the deploy hook URL directly in your workflow file. Store it as an encrypted secret.

1. Go to your `cryptotrading` repo on GitHub → **Settings → Secrets and variables → Actions**.
2. Click **New repository secret**.
3. Name: `RENDER_DEPLOY_HOOK`, value: the URL you copied. Click **Add secret**.

GitHub encrypts the value — it will never appear in logs or workflow output.

---

## Step 5 — Write the workflow

Create `.github/workflows/deploy.yml` in your `cryptotrading` repo:

```yaml
name: Deploy to Render

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Trigger Render deploy hook
        run: |
          curl --silent --show-error --fail \
            -X POST "${{ secrets.RENDER_DEPLOY_HOOK }}"
```

Commit and push:

```bash
git add .github/workflows/deploy.yml
git commit -m "chore: add deploy workflow"
git push
```

---

## Step 6 — Watch it run

1. Go to your repo on GitHub → **Actions** tab.
2. Click **Deploy to Render** — watch the `curl` step execute.
3. Open your Render dashboard — a new deploy will be in progress.
4. Once done, your live URL serves the updated app. Every future push to `main` triggers this automatically.

---

## How secrets work

```mermaid
flowchart LR
    A["GitHub Secret\nRENDER_DEPLOY_HOOK"] -- "injected at runtime" --> B["${{ secrets.RENDER_DEPLOY_HOOK }}"]
    B --> C["curl POST URL"]
    C --> D["Render API"]
```

`${{ secrets.RENDER_DEPLOY_HOOK }}` is a **context expression** — GitHub replaces it with the encrypted value when the workflow runs. The URL never appears in your code, logs, or git history.

If the key is ever exposed, generate a new deploy hook in Render, update the GitHub secret, and the next push picks it up automatically.

---

## Key concepts introduced in Part 2

| Concept | Where you used it |
|---|---|
| `on: push` trigger | Runs the workflow on every push to `main` |
| `secrets` context | `${{ secrets.RENDER_DEPLOY_HOOK }}` — encrypted value injected at runtime |
| `curl` in a `run:` step | Calling an external API from a workflow |
| Deploy hook | A URL-based trigger that tells Render to pull and redeploy |
| `requirements.txt` | Dependency manifest Render uses to install your app |
