# Marketing Audit Copilot

Marketing Audit Copilot is a Python-based internal MVP for G2A Marketing. It accepts a website URL, extracts website, SEO, CTA, UX, and marketing signals, scores the site with rule-based checks, and prepares a structured audit report.

This repository is an internal agency tool foundation, not a public SaaS product.

## Tech Stack

- Python
- FastAPI
- Streamlit
- Playwright
- BeautifulSoup
- Pydantic
- Jinja2 HTML reports
- OpenAI API-ready architecture
- Pytest

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m playwright install chromium
```

On macOS or Linux, activate the virtual environment with:

```bash
source .venv/bin/activate
```

## Run the API

```bash
uvicorn app.main:app --reload
```

Health check:

```bash
curl http://127.0.0.1:8000/health
```

Audit endpoint:

```bash
curl -X POST http://127.0.0.1:8000/audit \
  -H "Content-Type: application/json" \
  -d "{\"url\":\"https://example.com\"}"
```

## Run the Streamlit UI

```bash
streamlit run streamlit_app.py
```

## Run Tests

```bash
pytest
```

## Repository Structure

```text
app/
  audit/       Shared deterministic audit workflow
  ai/          OpenAI-ready abstractions and prompt boundaries
  analyzers/   Rule-based audit logic
  models/      Pydantic data contracts
  reports/     HTML report rendering and PDF export boundary
  scraper/     Playwright fetching and BeautifulSoup extraction
  utils/       Shared helpers
docs/          Product, architecture, scoring, report, prompt, and test docs
tests/         Pytest coverage
```

## MVP Flow

1. User enters a website URL.
2. The system fetches the page.
3. The system extracts structured website data.
4. Rule-based analyzers score SEO, CTA clarity, content clarity, UX/trust, and technical basics.
5. The system creates a structured audit JSON object.
6. The system renders an HTML report.
7. The Streamlit UI previews the result, shows the JSON payload, and offers a basic PDF download.
8. The report layer remains ready for a future branded HTML-to-PDF renderer.

The HTML report includes:

- Visual score blocks with deterministic status labels: Strong, Watch, or Needs attention.
- An audit snapshot with CTA, conversion path, contact, and trust signal counts.
- Extracted evidence lists for CTAs, conversion paths, contact elements, trust elements, links, and image alt text coverage.

## Sample Audit Coverage

The test suite includes five deterministic sample pages that audit the full extraction, analyzer, and report rendering path without external network access:

- Complete growth agency
- Missing marketing basics
- Ecommerce product page
- Lead generation service
- Thin blog article

Run only the sample audit coverage with:

```bash
pytest tests/test_audit_sample_pages.py
```

## Optional AI Recommendation Enrichment

The deterministic `/audit` flow does not require an OpenAI API key. AI enrichment lives behind `app/ai` and can generate a structured `AuditRecommendationOutput` from `WebsiteData`, `AuditResult`, and optional operator context.

The AI prompt includes grounding rules that require evidence for every recommendation and preserve rule-based scores.

## Out of Scope

- Authentication
- Payments
- Database persistence
- SaaS dashboards
- User accounts
- Multi-tenant billing or permissions
"# marketing-audit-copilot" 
