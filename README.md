# learn-x

A lightweight, reusable template for **AI-mentored learning** of any programming language, framework, or engineering topic.

Instead of getting direct copy-paste answers, this template configures your AI coding assistant to act as a **structured mentor**—explaining concepts, edge cases, and ecosystem comparisons, storing lessons with mini exercises in `lesson/`, and tracking your daily progress in `learning-progress/`.

## Repository Structure

```text
learn-x/
├── AGENTS.md                   # Mentor rules & your learning profile
├── lesson/                     # Chapter summaries + mini exercises (xx-topic-name.md)
└── learning-progress/
    ├── format.json             # Daily progress log schema
    └── DD-MM-YYYY.json         # Daily progress logs (created as you learn)
```

## How to Use

### Option 1: Clone as Your Own New Repo (Recommended)
Replace `learn-go` with whatever you want to learn:

```bash
git clone https://github.com/fikrisyahid/learn-x.git learn-go
cd learn-go
rm -rf .git
git init -b main
```

*(On Windows PowerShell, use `Remove-Item -Recurse -Force .git` instead of `rm -rf .git`.)*

### Option 2: Fork on GitHub
1. Click **Fork** in the top-right corner of this repository on GitHub.
2. Rename the forked repo to your topic (e.g., `learn-go`, `learn-rust`, `learn-system-design`).
3. Clone your fork locally:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

### Start Learning
1. Open `AGENTS.md` and fill in the `[Fill in ...]` placeholders under **User Context** (your background, learning goal, coding style, and preferred language).
2. Open the folder in your AI coding assistant / IDE (e.g., Antigravity, Cursor, Claude Code, Codex, etc.) and reference `AGENTS.md` in your first prompt.
3. Learn chapter by chapter—your mentor will create `lesson/xx-topic-name.md` files and update `learning-progress/DD-MM-YYYY.json` as you go.
