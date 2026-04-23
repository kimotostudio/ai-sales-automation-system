# Architecture

This repository is the overview layer for a three-repository outreach workflow.

Pipeline:

`lead-finder -> demo-generator -> human review -> playwright-automation`

## Purpose

The system is split into focused repositories so each stage stays understandable and independently runnable:

1. discover and score candidate businesses
2. generate a tailored demo page or outreach asset
3. automate repetitive browser-side outreach steps after review

The architectural point is simple: each stage produces structured output for the next stage instead of relying on manual copy-paste or untracked notes.

## High-Level Flow

```text
Search queries / source lists
    -> lead-finder
    -> normalized lead records
    -> demo-generator
    -> generated page or outreach asset
    -> human review
    -> playwright-automation
    -> logs, screenshots, and status records
```

## Repository Roles

### 1. `lead-finder`

Repository:
`https://github.com/kimotostudio/lead-finder`

Recommended entry points:

- `web_app/app.py` for the main UI flow
- `tools/run_fukuoka_city_search.py` for the clearest current batch flow

Responsibility:

- collect candidate businesses
- filter weak matches and low-quality domains
- score website weakness and small-business fit
- export reviewable CSV data for downstream use

Typical output:

- normalized lead CSVs
- scored lead rows with website/contact metadata

### 2. `demo-generator`

Repository:
`https://github.com/kimotostudio/demo-generator`

Recommended entry points:

- `auto_generate.py` for the main operational generation path
- `generate.py` for the simpler TSV-based sample path

Responsibility:

- accept approved leads or worklog rows
- apply existing HTML templates and image assets
- generate a tailored page or demo asset for outreach
- write generation logs for review

Typical output:

- generated HTML pages
- output folders per template
- `generation_log.csv`

### 3. `playwright-automation`

Repository:
`https://github.com/kimotostudio/playwright-automation`

Recommended entry points:

- `src/main.py` for the main automation runner
- `src/staff_review_app.py` for the local review dashboard
- `src/prefill_only.py` for no-submit prefill runs

Responsibility:

- open reviewed target pages and forms
- prefill fields or run semi-automated outreach flows
- capture screenshots and logs
- keep execution reviewable instead of fully opaque

Typical output:

- screenshots
- review queue CSVs
- result logs and summaries

## Data Handoffs

### From `lead-finder` to `demo-generator`

Minimum useful record shape:

```json
{
  "company_name": "Example Corp",
  "website": "https://example.com",
  "contact_page": "https://example.com/contact",
  "industry": "Local service business",
  "location": "Fukuoka, Japan",
  "notes": "Potential fit for tailored demo page"
}
```

### From `demo-generator` to `playwright-automation`

Minimum useful handoff:

```json
{
  "company_name": "Example Corp",
  "contact_page": "https://example.com/contact",
  "demo_url": "https://demo.example.com/example-corp",
  "message_context": "Approved outreach payload"
}
```

In practice, the handoff is file-based and operational rather than a formal API contract.

## Where AI Is Used

AI should be described precisely.

- In `lead-finder`, AI may be used for relevance filtering or verification when enabled.
- In `demo-generator`, AI may support content or structure generation where that exists in the implementation.
- `playwright-automation` is primarily deterministic browser automation, not an AI system.

That distinction matters for credibility.

## Review and Safety Points

The workflow is designed around visible checkpoints.

- leads should be reviewed before asset generation or live use
- generated pages should be checked before outreach
- browser automation should keep screenshots and logs
- semi-automated or no-submit modes are important for safe operation
- sensitive lead data and screenshots should be redacted before public sharing

## Portfolio Positioning

The strongest accurate framing is:

"I built a modular workflow where structured lead discovery feeds tailored web assets, which then feed controlled browser automation."

That is stronger and more credible than presenting the repos as unrelated scripts or calling everything AI.
