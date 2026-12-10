# ScamShield

An AI agent that checks whether a message is a scam.

| | |
|---|---|
| Student | Daniyal R |
| USN | 2112408014 |
| Class | Data Science |
| Course | BTAM531, Artificial Intelligence |
| Assessment | CIA 3: Design and Development of an Intelligent AI Agent |

## What it does

Paste an SMS, WhatsApp message or email and who sent it. The agent checks the words, the links and the sender with five tools, compares the message with eight common scam types in India, and gives a verdict out of 100, the reasons, and what to do next.

## Run it

Python 3.10 or newer. Nothing to install.
First put your Groq key in `.env` (see [The model and your Groq key](#the-model-and-your-groq-key)).

```bash
python web.py --open        # the website, at http://127.0.0.1:8931
python main.py "Your SBI account will be blocked today. Update KYC at sbi-kyc-update.xyz" --sender +919812345678
python -m unittest -v          # the tests
```

The website has three pages: a home page, the working page (`check.html`) where you use the agent and
watch each step as it happens, and a How it works page that explains the design.

## The model and your Groq key

The key goes in one place: the `.env` file in this folder.

1. Get a free key: sign in at https://console.groq.com, open **API Keys**, then **Create API Key**.
2. Copy `.env.example` to `.env` (same folder) and paste the key after `GROQ_API_KEY=`.
3. Start the website again. The working page says "Model ready: Groq".

`.env` is in `.gitignore`, so the key stays on your laptop and is never pushed to GitHub.
Never paste the key into any other file.

On the website, Quick uses Llama 3.1 8B, Balanced uses Llama 3.3 70B and Deep uses GPT-OSS 120B, all on Groq.
Offline runs the tools with no model and fills the answer from a template.

With no Groq key, the agent looks for, in order: Claude Code on this computer (signed in), `GEMINI_API_KEY`,
`ANTHROPIC_API_KEY`, then Ollama on this laptop. `AGENT_PROVIDER` forces one (`groq`, `claude`, `gemini`,
`anthropic`, `ollama`, `offline`); `AGENT_MODEL` changes the model name.

## Files

| Path | What it is |
|---|---|
| `scamshield/loop.py` | The agent loop: think, pick a tool, read the result, repeat, then answer |
| `scamshield/model.py` | One function that talks to the model (Claude Code, Gemini, Anthropic, Ollama) |
| `scamshield/checks.py` | This agent: its tools, rules and answer layout |
| `scamshield/data/` | The facts the tools use |
| `main.py` | Run the agent in the terminal |
| `web.py` | The website's server (standard library only) |
| `web/` | The website: HTML, CSS, JavaScript, fonts and pictures |
| `tests/test_scamshield.py` | Unit tests |
| `.env.example` | Where your Groq key goes: copy it to `.env` |
| `docs/REPORT.md`, `docs/REPORT.pdf` | The project report |
| `docs/screenshots/` | Screenshots of the working application |
| `docs/slides/` | The slides |

## Put it on GitHub

1. Sign in at github.com and create a new **public** repository named `ScamShield`. Leave it empty (no README).
2. In this folder, run:

```bash
git init
git add .
git commit -m "ScamShield: AI agent, website, tests and report"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ScamShield.git
git push -u origin main
```

Or upload the files with the "uploading an existing file" link on the empty repository page.
3. Open the repository link in a private window to check that it is public, then submit the link.
