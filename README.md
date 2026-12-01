# SentinAI — Multi-Agent Code Review and Security Auditor

![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python) ![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B) ![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph-1C3C3C) ![RAG](https://img.shields.io/badge/Retrieval-ChromaDB-success)

**SentinAI** is a Streamlit application for reviewing uploaded Python and JavaScript source files. It combines local parsing, retrieval of local security references and three specialist LLM review agents. Findings are returned as structured JSON and a downloadable Markdown report.

## Demo video

[Watch the SentinAI multi-agent code auditor demo on LinkedIn](https://lnkd.in/p/dHYFXtfd)

> The health score is a deterministic triage indicator based on finding severity, not a certified security rating. LLM findings require human validation.

## Review architecture

```mermaid
flowchart TD
 A[Uploaded source files] --> B[Local parsing]
 B --> C[Python AST / Esprima]
 C --> D[Retrieve local security references]
 D --> E[LangGraph review workflow]
 E --> F[Security agent]
 E --> G[Bug and reliability agent]
 E --> H[Documentation agent]
 F --> I[Structured findings]
 G --> I
 H --> I
 I --> J[Severity scoring]
 J --> K[JSON and Markdown reports]
```

## Capabilities
- Python AST parsing and JavaScript parsing through Esprima/Node.js.
- Specialist security, reliability/bug and documentation reviews.
- Local ChromaDB reference retrieval.
- Structured findings with severity and file attribution.
- JSON output and downloadable Markdown report.
- Groq as default LLM provider, with optional OpenAI configuration.

## Stack
Python 3.11+, Streamlit, LangGraph, LangChain, Groq, optional OpenAI, ChromaDB, Sentence Transformers, Python AST, Esprima, Node.js and Docker.

## Requirements
- Python 3.11+
- Node.js and npm
- Groq API key, or configured OpenAI credentials
- Internet access on first run if an embedding model must be downloaded

## Installation

```bash
git clone https://github.com/M-Abdullah-Shahzad/sentinai-multi-agent-code-auditor.git
cd sentinai-multi-agent-code-auditor
python -m venv .venv
```

Activate:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
npm ci
```

## Configure environment

Copy the example file:

```powershell
# Windows
Copy-Item .env.example .env
```

```bash
# macOS/Linux
cp .env.example .env
```

Set `GROQ_API_KEY`. For OpenAI, configure `SENTINAI_LLM_PROVIDER=openai` and `OPENAI_API_KEY` as documented in the example file. Never commit populated environment files or API keys.

## Run

```bash
streamlit run app.py
```

Open the local Streamlit URL, usually `http://localhost:8501`.

### Docker

```bash
docker build -t sentinai .
docker run --rm -p 8501:8501 --env-file .env sentinai
```

## Tests

```bash
pytest -q
```

The repository's documented tests cover response parsing, deterministic severity scoring and local parser behaviour; they do not make live LLM calls.

| Test area | Validation |
|---|---|
| Python parser | Valid and invalid Python source |
| JavaScript parser | Valid and invalid JavaScript source |
| Response parsing | Structured agent output can be parsed |
| Severity score | Same findings produce deterministic score |
| Report generation | JSON and Markdown outputs are formed |
| Provider failure | Missing/invalid credentials produce a handled error |

The table includes recommended checks; only the test command and coverage described above are asserted as repository documentation.

## Limitations and security
- LLM findings may be incomplete or incorrect.
- Static parsing is not full program analysis and does not execute uploaded code.
- The RAG reference set is local, not a live vulnerability database.
- Uploaded code is sent to the configured model provider; do not submit confidential source without authorization.
- This does not replace professional penetration testing or human security review.

## License
See repository for licensing terms.
