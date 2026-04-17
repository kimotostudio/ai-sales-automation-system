# Architecture

This document explains the system as a connected workflow across three repositories.

## Scope

The system is split into three responsibilities:

1. lead discovery and data preparation
2. landing page or demo generation
3. browser-based outreach automation

The key architectural point is that each stage produces structured output for the next stage instead of passing unstructured manual notes.

## High-Level Data Flow

```text
Search queries / source lists
    -> lead-finder
    -> normalized lead records (CSV / JSON)
    -> demo-generator
    -> generated demo or landing page assets
    -> playwright-automation
    -> execution logs, screenshots, and status records
```

## Repository Roles

### 1. `lead-finder`

Purpose:
Collect target company data and convert it into a clean machine-readable format.

Typical responsibilities:

- receive search keywords, target segments, or source URLs
- fetch or parse candidate lead records
- normalize fields such as company name, website, contact page, region, and notes
- remove duplicates or low-quality records
- export CSV or JSON for downstream use

Primary output:

- `leads.csv`
- `leads.json`

### 2. `demo-generator`

Purpose:
Turn lead or company context into a usable outreach asset such as a personalized landing page.

Typical responsibilities:

- accept a lead record or company profile as input
- build a content payload from structured lead data
- optionally use AI for draft copy or page content generation
- inject content into an HTML template or site generator flow
- export a previewable page or static bundle

Primary output:

- generated HTML pages
- asset folders
- preview URLs or local build output

### 3. `playwright-automation`

Purpose:
Automate repetitive browser actions after the lead and demo asset have been prepared and reviewed.

Typical responsibilities:

- load the approved target record and outreach payload
- open contact pages or outreach forms
- fill known fields and attach approved links or message content
- submit or dry-run the workflow depending on configuration
- record logs, screenshots, and success or failure status

Primary output:

- execution logs
- screenshots
- run summaries
- status CSV or JSON

## Script-Level Responsibility Map

The exact filenames were not available in this workspace, so this section is described by script responsibility rather than hardcoded file names.

### `lead-finder` script types

- collection script: gathers raw lead candidates from queries or source lists
- parsing script: extracts the fields needed for outreach
- normalization script: standardizes fields and output schema
- export script: writes clean CSV or JSON for downstream use

### `demo-generator` script types

- input loader: reads lead data or company context
- prompt/content builder: converts lead context into page-ready content
- template renderer: generates the actual landing page files
- preview/build script: outputs a page for review before use

### `playwright-automation` script types

- runner script: starts the browser automation job
- selector/form logic: maps approved data to page fields
- logging module: records run status, errors, and output
- screenshot or trace module: captures evidence of what happened in the browser

## Where Automation Happens

Automation is used in three different ways:

### Data automation

`lead-finder` reduces manual prospect research by collecting and structuring lead information.

### Content automation

`demo-generator` reduces manual page setup by turning structured company context into a reusable page output.

### Browser automation

`playwright-automation` reduces repetitive submission work by automating browser-side actions with Playwright.

## Where AI Is Used

AI should be presented as a focused subsystem, not as vague branding.

Recommended framing:

- AI is used in `demo-generator` when generating first-draft copy, adapting page sections, or structuring page content from lead context.
- AI may also be used upstream for lead enrichment, classification, or scoring if that exists in your implementation.
- Playwright itself is not "AI." It is deterministic browser automation and should be described that way.

That distinction matters because recruiters will trust the system more when AI and automation are described precisely.

## Example Data Contract

An example handoff from `lead-finder` to `demo-generator`:

```json
{
  "company_name": "Example Corp",
  "website": "https://example.com",
  "contact_page": "https://example.com/contact",
  "industry": "B2B SaaS",
  "location": "Tokyo, Japan",
  "notes": "Potential fit for personalized sales demo"
}
```

An example handoff from `demo-generator` to `playwright-automation`:

```json
{
  "company_name": "Example Corp",
  "contact_page": "https://example.com/contact",
  "demo_url": "https://demo.example.com/example-corp",
  "outreach_message": "Short approved message with relevant link"
}
```

## Operational Guardrails

- keep a human review step before any live outreach
- redact sensitive data in screenshots and public examples
- store logs so runs can be audited later
- avoid publishing private lead data in GitHub screenshots
- separate demo or test mode from live submission mode

## Portfolio Positioning

The strongest hiring narrative is:

"I designed a modular automation workflow where structured lead data flows into generated web assets and then into controlled browser automation."

That is much stronger than presenting the repos as unrelated scripts.
