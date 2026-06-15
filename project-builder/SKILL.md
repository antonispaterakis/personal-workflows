---
name: project-builder
description: >
  Scaffolds a new project idea into a fully initialized GitHub repository.
  Use this skill ALWAYS when the user says: "scaffold project", "new project",
  "initialize repo", "build this idea", "start the project", or any variation
  of wanting to turn an idea into a working codebase on GitHub.
  THIS SKILL EXECUTES — it creates real files and pushes to GitHub.
compatibility: "Requires bash tool, git. Optional: gh CLI or GITHUB_TOKEN for auto GitHub repo creation."
---
# Project Builder

Turns a project idea into a working GitHub repository in one session.
Works in Claude Code and Cowork.

---

## Step 0 — Gather Context

Before writing a single file, ask (or infer from context):

1. **Project name** (kebab-case, e.g. `my-project`)
2. **One-line description** (for README + GitHub)
3. **Project type** — pick the closest:
   - `python-api` → FastAPI + optional DB
   - `python-agent` → CrewAI / Anthropic SDK pipeline
   - `python-mcp` → FastMCP server
   - `fullstack` → FastAPI backend + React/Vite frontend
   - `react-app` → Frontend only (Vite + React + Tailwind)
   - `n8n-workflow` → n8n JSON export + documentation
   - `data-science` → Jupyter + pandas/sklearn skeleton
4. **Key features** (bullet list — keeps README honest)
5. **GitHub visibility** — public or private? (default: public)

---

## Step 1 — Check Environment

```bash
which git && git --version
which gh && gh --version 2>/dev/null || echo "gh not installed"
echo "GITHUB_TOKEN set: ${GITHUB_TOKEN:+yes}"
python3 --version 2>/dev/null || echo "no python3"
node --version 2>/dev/null || echo "no node"
```

---

## Step 2 — Scaffold by Project Type

### `python-api` (FastAPI)

```
{project-name}/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── routes/__init__.py
│   ├── models/__init__.py
│   └── services/__init__.py
├── tests/test_main.py
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
└── Dockerfile  (optional)
```

**main.py starter:**
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(title="{Project Name}", version="0.1.0")
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])

@app.get("/health")
async def health():
    return {"status": "ok"}
```

**requirements.txt:**
```
fastapi>=0.110.0
uvicorn[standard]>=0.27.0
python-dotenv>=1.0.0
pydantic>=2.0.0
anthropic>=0.25.0
```

---

### `python-agent` (CrewAI / Anthropic)

```
{project-name}/
├── agents/__init__.py
├── agents/{main_agent}.py
├── tools/__init__.py
├── pipelines/main.py
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

**requirements.txt:**
```
anthropic>=0.25.0
crewai>=0.28.0
python-dotenv>=1.0.0
rich>=13.0.0
```

---

### `python-mcp` (FastMCP server)

```
{project-name}/
├── server.py
├── tools/__init__.py
├── resources/__init__.py
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

**server.py starter:**
```python
from fastmcp import FastMCP

mcp = FastMCP("{Project Name}")

@mcp.tool()
def hello(name: str) -> str:
    """A sample tool."""
    return f"Hello, {name}!"

if __name__ == "__main__":
    mcp.run()
```

**requirements.txt:**
```
fastmcp>=0.9.0
python-dotenv>=1.0.0
anthropic>=0.25.0
```

---

### `fullstack` (FastAPI + React/Vite)

```
{project-name}/
├── backend/
│   ├── app/main.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/App.jsx
│   ├── src/main.jsx
│   ├── src/components/
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── tailwind.config.js
├── .gitignore
├── README.md
└── docker-compose.yml  (optional)
```

```bash
cd frontend && npm create vite@latest . -- --template react && npm install tailwindcss @tailwindcss/vite
```

---

### `react-app` (Frontend only)

```bash
npm create vite@latest {project-name} -- --template react
cd {project-name}
npm install tailwindcss @tailwindcss/vite lucide-react
```

---

## Step 3 — Generate Standard Files

### `.gitignore` (Python)
```
__pycache__/
*.py[cod]
.env
.venv/
venv/
dist/
build/
.DS_Store
.pytest_cache/
node_modules/
```

### `.gitignore` (Node/React)
```
node_modules/
dist/
.env
.DS_Store
*.local
```

### `.env.example`
```
ANTHROPIC_API_KEY=your_key_here
PORT=8000
```

### `README.md` Template
````markdown
# {Project Name}

> {One-line description}

## Overview
{2-3 sentence summary}

## Features
- Feature 1
- Feature 2

## Tech Stack
- **Backend:** {stack}
- **Frontend:** {stack if applicable}
- **AI:** Anthropic API (Claude)

## Getting Started
```bash
git clone https://github.com/[your-github-username]/{project-name}
cd {project-name}
cp .env.example .env
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Status
🚧 In development — started {month year}
````

---

## Step 4 — Initialize Git + Push to GitHub

```bash
cd {project-name}
git init
git add .
git commit -m "feat: initial scaffold"
```

**If `gh` CLI available:**
```bash
gh repo create [your-github-username]/{project-name} \
  --{public|private} \
  --description "{description}" \
  --source=. --remote=origin --push
```

**If no `gh` CLI:**
```bash
git remote add origin https://github.com/[your-github-username]/{project-name}.git
git branch -M main
git push -u origin main
```

---

## Step 5 — Post-Scaffold Checklist

- [ ] README has accurate description and setup instructions
- [ ] `.env.example` has all required keys
- [ ] `.gitignore` is correct for the stack
- [ ] No real secrets committed (`git log` check)
- [ ] Repo live on GitHub

---

## Claude Instructions

- **Always ask for confirmation before pushing to GitHub** — irreversible
- **Never commit real API keys** — scan diff before `git add .`
- **Be opinionated on stack** if user hasn't chosen — default `python-api` for backends, `fullstack` for products
- **Scaffold = working skeleton**, not a blank main.py
