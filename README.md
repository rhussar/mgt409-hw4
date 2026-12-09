# Campus Customs — Homework 4

A course-project storefront for Yale apparel, with a searchable catalogue and a shopping assistant that looks up products in SQLite.

## Get started

### Try it

[See the storefront screenshot](hw4/output/storefront-preview.jpg). For a walkthrough, download the repository with **Code → Download ZIP**, extract it, and open `hw4/output/app_check.html` in your browser.

### Run locally

You’ll need **Python 3.12+**, **Node.js 20.19+** (or 22.12+), and the **course catalogue data ZIP**. Extract it into `hw4/` so you have `hw4/data/campus_customs.db` and `hw4/data/products/`. The catalogue and local accounts work with that data. To use AI chat, add your own `PORTKEY_API_KEY` or `OPENAI_API_KEY` in `hw4/.env` using the [example](hw4/.env.example).

Clone the repo and start the API:

```bash
git clone https://github.com/rhussar/mgt409-hw4.git
cd mgt409-hw4/hw4/backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8000
```

From the repository root in a second terminal:

```bash
cd hw4/frontend
npm ci
npm run dev
```

Open [localhost:5173](http://127.0.0.1:5173) and browse the catalogue. [See the full setup and project notes](hw4/README.md).

### Use a coding agent

```text
Help me explore https://github.com/rhussar/mgt409-hw4 locally.
Check for hw4/data/campus_customs.db and hw4/data/products first.
If I have the course data pack, help me start the storefront and verify the catalogue.
Ask me to enter a credential myself only if I want to use AI chat.
If the data pack is missing, open the included app_check.html walkthrough.
```
