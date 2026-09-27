## Overview
A long-only U.S. equity research pipeline, built as Jupyter notebooks and assisted by an LLM. Stage 1 writes a macro regime report, Stage 2 pulls company data, and Stage 3 ranks the companies, backtests the ranking and picks the month's portfolio. Only current S&P 500 companies can be chosen. Portfolio weights are a later stage.

## Environment
- The venv is `.venv`. Install packages with `.venv/bin/python -m pip install -r requirements.txt`.
- `.env` at the repo root holds the API keys (FRED, Gemini, Expected Parrot) and `SEC_USER_AGENT`, the name and email SEC requires on every request.
- The notebooks run in VS Code and call paid and rate-limited services, so don't re-run a whole notebook to check a small edit.
- To read a notebook's code without its outputs, load the `.ipynb` JSON and print each cell's `source`.
- Git strips notebook outputs with a required nbstripout filter that runs from `.venv`. If `git add` fails on a notebook, reinstall `requirements.txt`.

## Stage 1: macro report (`macro_report/macro_report_pull.ipynb`)
It saves to the relative path `macro_output/<date>/`, so run it from `macro_report/`.
- `MACRO_RELEVANCE_TEST` is the one definition of "on topic", used in every prompt.
- `REGIMES` drives both the regime options in the prompt and `parse_regime_summary()`, so add or change regimes only there.
- All Gemini calls go through `generate_text()`.
- The prompts allow only the supplied evidence and forbid stock picks. Keep both rules when editing a prompt.

## Stage 2: company data (`company_evaluation/1_collect_data_score_and_backtest.ipynb`)
Writes to `company_evaluation/Data/<date>/`. The company notebooks find the project root by looking for `requirements.txt`.
- Use the `Yahoo_Symbol` column (`BRK-B`, not `BRK.B`) with yfinance.
- Download RSS feeds with `requests`, then parse them with `feedparser.parse(content)`. feedparser's own downloader fails SSL checks silently on some installs.
- SEC data is fetched once per CIK (GOOGL and GOOG share one). `sp500_financials.csv` keeps every figure as reported in each filing, with its filing date. Filing text is saved once in `Data/sec_filings/<CIK>/<accession>/`, outside the dated folders.
- SEC's company-facts file can lag a new 10-K or 10-Q by months, so `filing_facts()` reads a missing filing's own XBRL. In `FINANCIAL_METRICS`, list total figures before narrower ones: a company's preferred label wins, so a narrower label listed first replaces the total (AXP revenue once came out at $41B instead of $72B).
- Set `EDGAR_LOCAL_DATA_DIR` before importing `edgartools`, or its download cache goes to `~/.edgar`. Call `set_identity()` before any request, or `edgartools` waits for typed input.

## Stage 3: evaluation
Built in phases, each writing to the same dated `Data/` folder as Stage 2:
- **Phase 1** is the `EVALUATION` cells at the bottom of `1_collect_data_score_and_backtest.ipynb`. They score every company on price, financial and sentiment signals, apply gates, and backtest the ranking.
- **Phase 2** is `2_score_sec_filings_with_llm.ipynb`. Gemini reads each filing for a text score and red flags, and the notebook picks the survey finalists. A red flag (`FLAG_GATES`) in any filing from the past year drops the company.
- **Phase 3** is `3_pick_portfolio_with_llm_survey.ipynb`. It surveys an LLM through EDSL about each finalist and current holding, then turns the final ranking into this month's buys, keeps and sells.
- The user is graded on the Fama-French 3-factor (FF3) alpha of the final portfolio. Favor signals whose returns survive an FF3 adjustment. Returns from market beta, size or value count as factor exposure, not alpha, so the composite has no valuation ratios.
- `SIGNALS` is the one definition of each signal's group and direction. The groups count equally, and financial signals are ranked within their GICS sector.
- Every signal is computed as of a date, from data filed or priced by then, so one code path scores today and every backtest month. Keep the live model and the backtested model identical.
- Only the Price and Financials groups are backtested: old news coverage is thin, and an LLM knows what happened after old data. For the same reason, the survey shares the final score with the composite (an average of their percentiles) instead of deciding it.
- The backtest includes only today's S&P 500 members, which inflates its alpha. Judge the ranking by "Top minus all scored".
- 10-Q flow figures are year to date, so build trailing-twelve-month figures with `trailing_twelve_months()`.
- Per-share figures and share counts are split-adjusted to the as-of date with `adjust_for_splits()`.
- Keep `FINANCIALS_YEARS` at least `BACKTEST_YEARS + 2`, because growth compares two trailing years.
- After changing Phase 2's prompt or `FilingAssessment`, raise `TEXT_PROMPT_VERSION`, or each filing's cached assessment is reused.
- Topic scores are null when a filing doesn't address the topic, so routine filings don't pull averages toward neutral.
- To save Gemini calls, 8-Ks are filtered by item number before any call (`ROUTINE_8K_ITEMS`, `RED_FLAG_8K_ITEMS`), and each company's 8-Ks share one call.
- Phase 2's `generate_text()` paces calls under Gemini's per-minute limits. At the daily cap the run stops, and re-running continues where it stopped.
- The user updates `company_evaluation/current_holdings.csv` after trading. The notebooks only read it.
- The survey prompt never shows composite scores or ranks, because the LLM would repeat them back.
