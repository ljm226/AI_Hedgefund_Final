## Overview
A long-only U.S. equity research pipeline, built as Jupyter notebooks and assisted by an LLM. Stage 1 writes a macro regime report, Stage 2 pulls company data, and Stage 3 ranks the companies, backtests the ranking and picks the month's portfolio. Portfolio weights are a later stage. `main.py` is a scratch demo, not an entry point.

## Environment
- The venv is `.venv`, on Python 3.13, because EDSL doesn't install on 3.14. Install packages with `.venv/bin/python -m pip install -r requirements.txt`.
- `.env` at the repo root holds `FRED_API_KEY`, `GOOGLE_API_KEY` (for Gemini), `SEC_USER_AGENT` (the name and email SEC requires on every request) and `EXPECTED_PARROT_API_KEY` (for the EDSL survey).
- The notebooks run in VS Code with the `.venv` kernel. Cells share variables, so run them top to bottom.
- A full run calls paid and rate-limited services: Gemini, Expected Parrot, Google News RSS, Wikipedia, FRED and Yahoo Finance. Don't re-run a whole notebook to check a small edit.
- To read a notebook's code without its outputs, load the `.ipynb` JSON and print each cell's `source`.

## Stage 1: macro report (`macro_report/macro_report_pull.ipynb`)
Gathers FRED indicators (`FRED_INDICATORS`), Google News headlines (`MACRO_NEWS_QUERIES`) and Wikipedia year pages (`wiki_urls`). Gemini condenses the news and the Wikipedia text, then writes a report that labels the source of each statement. The notebook saves `<date>_macro_prompt.txt` before the Gemini call and `<date>_macro_report.txt` after it. Both go in `macro_output/<date>/`, a path relative to the working directory, so the notebook must run from `macro_report/`.
- `MACRO_RELEVANCE_TEST` is the one definition of "on topic" and is embedded in every prompt. Change relevance there.
- `REGIMES` drives both the regime options in the prompt and `parse_regime_summary()`. The parser produces `macro_regime`, which later stages will use. Add or change regime variables only in `REGIMES`.
- All Gemini calls go through `generate_text()`, which retries failed calls and warns when a reply is cut off.
- The prompts allow only the supplied evidence and forbid stock picks. Keep both rules when editing a prompt.

## Stage 2: company data (`company_evaluation/1_collect_data_score_and_backtest.ipynb`)
Writes to `company_evaluation/Data/<date>/`. It finds the project root by looking for `requirements.txt`.
- `TEST_LIMIT_FIRMS` limits how many companies are processed (`None` means the full index). Each `force_new_*` flag rebuilds its dataset instead of loading the CSV already saved for today.
- The company list comes from Wikipedia's S&P 500 list. Use the `Yahoo_Symbol` column (for example `BRK-B`) with yfinance.
- Each company's Google News headlines are scored with VADER and turned into 7-, 30- and 90-day sentiment and acceleration features.
- Download RSS feeds with `requests`, then parse them with `feedparser.parse(content)`. feedparser's own downloader fails SSL checks silently on some installs.
- `fetch_yahoo_snapshot()` pulls yfinance fields for each ticker, pausing between tickers and retrying failures.
- The SEC section fetches each CIK once (share classes like GOOGL and GOOG share one) and writes two files. `sp500_financials.csv` holds the `FINANCIAL_METRICS` figures exactly as reported, one row per figure, period and filing, with the filing date. `sp500_filing_sections.csv` lists every 10-K, 10-Q and 8-K section, with an `is_core` flag. Text is saved in `Data/sec_filings/<CIK>/<accession>/`, which isn't tied to a date, and each filing is downloaded only once. `FILINGS_AS_OF` limits both files to what had been filed by that date.
- SEC's company-facts file can take months to include a new 10-K or 10-Q. When a filing is missing from it, `filing_facts()` reads the figures from that filing's own XBRL instead. In `FINANCIAL_METRICS`, list total figures before narrower ones: a company's preferred label wins, so a narrower label listed first replaces the total (AXP revenue once came out at $41B instead of $72B).
- Set `EDGAR_LOCAL_DATA_DIR` before importing `edgartools`, or its raw download cache goes to `~/.edgar`. The notebook empties that cache after each run, because the saved `.txt` sections are the copy that's kept. Call `set_identity()` before any request, or `edgartools` stops and waits for typed input.

## Stage 3: evaluation
Built in phases, each writing to the same dated `Data/` folder as Stage 2:
- **Phase 1** is the `EVALUATION` cells at the bottom of `1_collect_data_score_and_backtest.ipynb`. They score every company on price, financial and sentiment signals, apply gates, and backtest the ranking. Output: `sp500_composite_scores.csv` and `backtest_*.csv`.
- **Phase 2** is `company_evaluation/2_score_sec_filings_with_llm.ipynb`, run after Stage 2 and Phase 1. It reads each filing with Gemini, adds a text score and red-flag gates, and picks the survey finalists. Output: `sp500_final_scores.csv`, plus `sp500_filing_assessments.csv` with each filing's scores, flags and summary. It uses the newest dated folder and scores as of the Phase 1 `as_of` date.
- **Phase 3** is `company_evaluation/3_pick_portfolio_with_llm_survey.ipynb`, run after Phase 2. It surveys an LLM through EDSL about each finalist and each current holding, then turns the final ranking into this month's buys, keeps and sells. Output: `sp500_survey_answers.csv`, `sp500_final_ranking.csv` and `sp500_portfolio.csv`.
- The user is graded on the Fama-French 3-factor (FF3) alpha of the final portfolio. Favor signals whose returns survive an FF3 adjustment. Returns from market beta, size or value count as factor exposure, not alpha, so the composite has no valuation ratios.
- `SIGNALS` is the one definition of each signal's group and direction. The groups count equally, and financial signals are ranked within their GICS sector.
- Every signal is computed as of a date, from data filed or priced by then, so one code path scores today and every backtest month. Keep the live model and the backtested model identical.
- Only the Price and Financials groups are backtested. Old Google News coverage is thin, and an LLM already knows what happened after an old filing. When `FILINGS_AS_OF` is set, sentiment is left out of the live score, since the news pull only covers today.
- 10-Qs report the year to date, and cash flow statements report nothing else. So trailing-twelve-month figures are the year to date, plus the last fiscal year, minus the same year-to-date period a year earlier.
- EPS and share counts are converted to the as-of date's share basis using the yfinance split history. yfinance also records spin-offs as splits with odd ratios (3M's 1.196), so `is_real_split()` keeps only simple fractions.
- Keep `FINANCIALS_YEARS` at least `BACKTEST_YEARS + 2`, because the growth figures compare two trailing years.
- Ken French publishes the factors a few weeks after each month ends, so the backtest ends at the last published month.
- The backtest includes only today's S&P 500 members, which inflates its alpha. Judge the ranking by "Top minus all scored".
- Phase 2 saves each filing's Gemini assessment as `text_eval_v<TEXT_PROMPT_VERSION>.json` next to its sections, and never reads that filing again. After changing the prompt or `FilingAssessment`, raise `TEXT_PROMPT_VERSION` so every filing is read again.
- Topic scores are null when a filing doesn't address the topic, so routine filings don't pull averages toward neutral.
- Gemini calls are limited by count, so 8-Ks are cut by item number before any call:
  - 8-Ks whose items are all in `ROUTINE_8K_ITEMS` are skipped.
  - 8-Ks older than `RECENT_8K_DAYS` count only toward red flags, so they're read only when they carry an item in `RED_FLAG_8K_ITEMS`.
  - 8-Ks that couldn't be split into items are always read.
- Each company's 8-Ks share one call, up to `MAX_BATCH_CHARS`. Every 8-K still gets its own assessment and saved file. An 8-K missing from the reply is read again on the next run.
- A red flag (`FLAG_GATES`) in any filing from the past year drops the company.
- Gemini's free tier allows 15 requests and 250,000 input tokens per minute, plus a daily cap. The token limit sets the pace: 30 companies take about 17–20 minutes, and the full index takes more than a day.
  - That notebook's `generate_text()` holds calls back to stay under `GEMINI_REQUESTS_PER_MINUTE` and `GEMINI_TOKENS_PER_MINUTE`. It estimates 3 characters per token, because financial tables use more tokens than prose.
  - A rate-limit message names the quota it hit and its value.
  - At the daily cap the run stops, and running it again continues where it stopped.
  - After enabling billing, raise both limits.
- `company_evaluation/current_holdings.csv` lists the current holdings, one `Symbol` per row. The user updates it after trading, and the notebook only reads it. A missing or empty file means no holdings.
- The survey can't be backtested either, so the final score averages the survey and composite percentiles rather than letting the survey decide. The survey prompt never shows composite scores or ranks, because the LLM would repeat them back.
- EDSL always sends temperature 1 to GPT-5 and o-series models, so `SURVEY_TEMPERATURE` affects only other models. Their token limit covers hidden reasoning as well as the reply. `Score:` comes last, so an answer cut off by `SURVEY_MAX_TOKENS` can't be scored.

## Important caveats
- The end goal is a program that picks stocks and sets their portfolio weights. Only current S&P 500 companies can be chosen.
