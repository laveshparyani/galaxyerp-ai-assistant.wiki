# GalaxyERP AI Assistant Wiki

An AI-powered ERP assistant built by Lavesh Paryani during the Gen AI Exchange Bootcamp (Ahmedabad).
It pairs a modern landing page with **ERP Buddy**, a natural-language chat assistant for inventory,
production planning, and GST-compliance questions.

Live demo: https://laveshparyani.github.io/galaxyerp-ai-assistant/

## What it is

- A responsive **static landing page** (HTML, CSS, vanilla JavaScript): hero, stats, features, FAQ, and contact.
- An embedded **ERP Buddy** chat widget - Dialogflow Messenger / Vertex AI Agent Builder - loaded
  client-side. It talks directly to a Google Cloud agent, so the web app itself needs no server-side AI.
- A small **Flask app** (`app.py`) + **Dockerfile** that served the page originally on Google Cloud Run.

## How it is hosted

The page is static, so it is hosted free and always-on on **GitHub Pages** via
`.github/workflows/pages.yml` (publishes `templates/index.html` on every push to `main`). No server,
no cold starts, no billing.

> The chat assistant only responds while its Google Cloud (Vertex AI) agent is active. If the agent's
> project is paused or deleted, the page still loads but ERP Buddy will not reply. The agent may also
> need the Pages domain added to its Dialogflow Messenger allowed-domains list.

## Project structure

```
app.py               small Flask app (serves the page; optional, for Docker/Cloud Run)
Dockerfile           container for the Flask app
requirements.txt     Flask + gunicorn
templates/index.html the landing page + embedded ERP Buddy widget (the deployed site)
inventory.csv/.txt   sample ERP inventory data
.github/workflows/   pages.yml (GitHub Pages deploy) and codeql.yml (code scanning)
```

## Running locally

```bash
pip install -r requirements.txt
python app.py        # http://localhost:8080
```

Or just open `templates/index.html` in a browser for quick front-end tweaks.

## Contributing and security

See [CONTRIBUTING](https://github.com/laveshparyani/galaxyerp-ai-assistant/blob/main/.github/CONTRIBUTING.md)
and, for vulnerabilities, [SECURITY](https://github.com/laveshparyani/galaxyerp-ai-assistant/blob/main/.github/SECURITY.md).
