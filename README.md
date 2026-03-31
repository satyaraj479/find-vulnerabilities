# 🔴 Vulnerability Monitoring Dashboard

A real-time vulnerability monitoring dashboard built with Streamlit, connected to live APIs for security intelligence.

## Features

- **Brave Search API** — searches for latest CVEs, malware, and security advisories
- **Claude AI (Haiku 4.5)** — analyses search findings and generates security insights
- **GitHub API** — scans your repositories for vulnerable dependency files
- **Execution Logging** — saves every workflow run as a JSON log

## Project Structure

```
find-vulnerabilities/
├── vulnerability-dashboard-integrated.py   # Main Streamlit app
├── pyproject.toml                          # Dependencies
├── .env                                    # API keys (not committed)
├── .env.example                            # Template for API keys
└── security-monitoring/
    ├── data/                               # Scan output data
    └── logs/                               # Execution logs
```

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/find-vulnerabilities.git
cd find-vulnerabilities
```

### 2. Install dependencies

```bash
pip install -e .
```

### 3. Configure API keys

Copy the example env file and fill in your keys:

```bash
cp .env.example .env
```

| Variable | Where to get it |
|---|---|
| `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com) |
| `BRAVE_SEARCH_API_KEY` | [api.search.brave.com](https://api.search.brave.com) |
| `GITHUB_TOKEN` | GitHub → Settings → Developer settings → Personal access tokens |

### 4. Run the dashboard

```bash
streamlit run vulnerability-dashboard-integrated.py
```

## Workflow

The dashboard runs a 4-step workflow:

1. **Search** — queries Brave Search API for vulnerability intel across 5 predefined queries
2. **Analyse** — sends findings to Claude Haiku 4.5 for AI-powered security analysis
3. **Scan** — checks your GitHub repos for dependency files containing known vulnerable packages
4. **Report** — generates a summary and saves a timestamped JSON execution log

## Tabs

| Tab | Description |
|---|---|
| ⚡ Real-Time Workflow | Run the full automated pipeline |
| 🔍 Manual Brave Search | Search any CVE or package manually |
| 🐙 GitHub Repository Scan | Scan any GitHub user's repos |
| 📝 Logs | View and download past execution logs |

## Requirements

- Python 3.10+
- Streamlit 1.35+
- Anthropic 0.49+
