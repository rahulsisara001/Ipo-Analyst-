# IPO Analysis Agent

An AI agent that researches an IPO and writes a report: financials, valuation vs peers, red flags, bull and bear cases, and a scorecard.

## How it works

Claude plans the research and uses these tools:

- **Web search** for filings, news and peer figures
- **calculate_ratios**, so ratios are computed in Python
- **Prospectus search and page reading**, when you give it a PDF

## Run on GitHub

1. Get an API key at https://platform.claude.com
2. In this repo, open **Settings → Secrets and variables → Actions** and add `ANTHROPIC_API_KEY`.
3. Open **Actions → Analyze IPO → Run workflow** and enter the company.
4. The report appears in the run summary.

In a public repo, anyone can read your run summaries.

## Run locally

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY="your-key"
python ipo_agent.py "Company name, exchange" --pdf prospectus.pdf
```

## Cost and limits

API usage and web searches are billed to your API account. Scanned PDFs are not supported. Check every figure against the prospectus. This is not financial advice.
