# Indian IPO Analysis Agent

An AI agent that researches an Indian IPO and writes a report: financials, valuation vs peers, red flags, bull and bear cases, and a scorecard.

## How it works

The Tauric model plans the research and uses these tools:

- **Web search and page reading** (DuckDuckGo and other engines, no key needed)
- **calculate_ratios**, so ratios are computed in Python
- **Prospectus search and page reading**, when you give it an RHP or DRHP

## Run on GitHub

1. Create an API key at https://tauric.ai/settings/api-keys
2. In this repo, open **Settings → Secrets and variables → Actions** and add `TAURIC_API_KEY`.
3. Open **Actions → Analyze IPO → Run workflow** and enter the company.
4. The report appears in the run summary.

In a public repo, anyone can read your run summaries.

## Run locally

```bash
pip install -r requirements.txt
export TAURIC_API_KEY="your-key"
python ipo_agent.py "Company name, NSE" --pdf rhp.pdf
```

## Limits

Each run uses your daily Tauric AI credits. Free web search can be blocked or incomplete, so attach the RHP for reliable figures. Scanned PDFs are not supported. Check every figure against the prospectus. This is not financial advice.
