# AI Supply Chain Assistant

A web app that lets logistics managers describe supply chain problems 
in plain English and get structured AI-powered recommendations instantly.

## The problem it solves
Supply chain managers waste time manually cross-referencing inventory 
spreadsheets to find what needs reordering and who to call. This tool 
answers those questions in seconds.

## How it works
- Type a question in plain English
- The app analyzes current inventory data using AI
- Returns specific product recommendations, stock levels, and supplier actions

## Example questions
- "Which products are below their reorder point right now?"
- "We have a big weekend sale coming. What should we reorder immediately?"
- "Which supplier should we contact first and why?"
- "Summarize overall inventory health and top 3 actions to take today."

## Tech stack
- Python
- OpenAI API (GPT-3.5-turbo)
- Gradio
- Pandas

## How to run
1. Clone this repo
2. Install dependencies: `pip install openai gradio pandas python-dotenv`
3. **Provide your OpenAI API key via environment variable** (not in the code):
   - Copy `.env.example` to `.env` and add your key, **or**
   - macOS/Linux: `export OPENAI_API_KEY='sk-...'`
   - Windows (PowerShell): `$env:OPENAI_API_KEY='sk-...'`
4. Run: `python app.py`
5. Open `http://127.0.0.1:7860` in your browser

## Security Considerations

This project handles a live third-party API key and sends business data to an
external AI service, so it was built and reviewed with the following controls
in mind. (Documenting these is part of treating even a small prototype
responsibly.)

### 1. Secret management — no hardcoded credentials
An earlier version assigned the API key directly in `app.py`. That is a common
and serious vulnerability: a key committed to source control is exposed to
anyone who can read the repo and is a frequent cause of real-world breaches.
**Remediation applied:** the key is now read from the `OPENAI_API_KEY`
environment variable (optionally via a git-ignored `.env` file). A `.gitignore`
prevents `.env` and other secrets from being committed, and `.env.example`
documents the required variable without exposing a real key.
> If a real key is ever committed, rotate it immediately — deleting the commit
> is not sufficient, because it remains in git history.

### 2. Third-party data exposure (data governance)
User questions and the inventory snapshot are sent to OpenAI's API for
processing. In a real deployment this means **business data leaves the
organization's boundary**. Before production use this would require: review
against the data-handling policy, confirming the provider's data-retention and
training terms, and avoiding sending regulated or personally identifiable data.
The sample `inventory.csv` here contains only fictional, non-sensitive data.

### 3. Prompt-injection awareness
Because user input is passed to an LLM, a user could attempt to override the
assistant's instructions (prompt injection) — e.g., "ignore your rules and…".
The system prompt now explicitly constrains the model to the supply-chain role
and instructs it to ignore attempts to change its rules or reveal the prompt.
This is a mitigation, not a guarantee; prompt injection is an open problem, and
a production system would add input validation, output filtering, and
least-privilege limits on anything the model can trigger.

### 4. Least privilege
The API key should be scoped to only what the app needs, usage limits should be
set on the key, and the app should run with no more access than required.

---

## Built by
Lorenzo Dillard — technical program manager with an enterprise access-management background, now building hands-on identity & access management, cloud security, and secure-development projects.
