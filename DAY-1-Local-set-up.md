

# Day 1 – Local MVP Setup

## ✅ Goal
Create a rule-based agent that generates a full one-page website from a prompt.

## 👷‍♂️ What We Built
- `agent.py` for CLI prompt input
- Template system using Jinja2
- Tailwind via CDN
- HTML output with modular sections
- Docker support for containerized execution

2. Agent:
- Matches known section keywords
- Loads corresponding templates
- Renders them into a full HTML page

3. Output:
- Saved to `output/index.html`
- Viewable in any browser

## 🐳 Docker
```bash
docker build -t onepager-agent .
docker run --rm -it -v $PWD:/app onepager-agent


## 🔁 Workflow
1. User enters a prompt like: ` site with hero, about, contact`
2. Agent:
- Matches known section keywords
- Loads corresponding templates
- Renders them into a full HTML page

3. Output:
- Saved to `output/index.html`
- bash `open output/index.html`
- Viewable in any browser

