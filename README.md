# daily-logs-sync

![daily-logs-sync — your journal, more meaningful over time](./assets/hero.png)

A small automation that turns your daily Google Docs journal entries into something more useful. Every entry gets backed up to GitHub, tagged by AI for mood, emotions, people, and themes, emailed back to you as flashbacks from 1 / 3 / 6 / 12 months ago like Google Photos memories, and streamed to PostHog so you can notice interesting patterns from your journaling.

You simply keep writing the way you already do. The system runs on Apps Script and uses Groq for inference.

▶️ **[Watch the video walkthrough](https://youtu.be/N4JE-jT3VMM)**

## What it does

- **Reads & backs up entries** — pulls your daily journal entries from a Google Doc (one Doc per month, one tab per day), converts each to clean markdown, and pushes to a private GitHub repo as `YYYY/MM/YYYY-MM-DD--slug.md` with YAML frontmatter
- **LLM-tagged frontmatter** — structured `mood`, `emotions`, `emotion_scores`, `people`, `activities`, `themes`, `summary` via [Groq](https://console.groq.com/docs/structured-outputs)
- **Email echoes** — periodic digest of past-self entries from 1 / 3 / 6 / 12 months ago, with LLM-generated highlights
- **PostHog events** — a `daily_log` event per entry with rich properties (date parts, day-of-week, weekend flag, dominant emotion, counts) ready for HogQL dashboards
- **Retryable sync** — unchanged tagged entries skip GitHub writes. PostHog delivery retries reuse the event ID and timestamp.
- **Backfill** — process existing Docs, import markdown into PostHog, or repair missing GitHub and PostHog metadata for a date range
- **Optional sentiment report** — weekly HTML chart (`reports/sentiment.html`) written back into the same repo
- **Self-hosted, no servers** — runs entirely on Google Apps Script's free time-based triggers

## Architecture

```
Google Doc (monthly)
    │
    ▼
Apps Script
    │
    ├──► Your private GitHub repo  (markdown + frontmatter)
    │       │
    │       └──► sentiment.html report
    │
    ├──► Gmail (echo digests)
    │
    └──► PostHog  (daily_log events)
```

> This repo holds the script + setup docs for reference. Your journal entries live in a separate **private** GitHub repo that you create and own.

## Getting started

You need a Google account and a private GitHub repo (the storage layer — required). Groq enables tagging and Echoes highlights. PostHog capture is optional.

> ⚠️ **Step 4 (Google Doc naming) is the most common setup snag.** If `dailyRun` finds no entry, jump there first.

### 1. Create the Apps Script project

1. Open [script.google.com](https://script.google.com) → **New project**
2. Replace the `Code.gs` content with [`apps-script.gs`](./apps-script.gs) from this repo
3. Save

### 2. Configure variables (not secrets — edit in code)

Inside the Apps Script editor, open the `Code.gs` file you just pasted into. The first 20-ish lines are a `// ===== CONFIG =====` block. These are plain configuration values, **not secrets** — edit them directly in the editor (don't add them as Script Properties), then **Save** (`Cmd/Ctrl + S`).

| Variable | What | Default |
|---|---|---|
| `GITHUB_OWNER` | Your GitHub username | `'USERNAME'` |
| `GITHUB_REPO` | Repo to sync into | `'daily-logs'` |
| `GITHUB_BRANCH` | Branch | `'main'` |
| `POSTHOG_HOST` | `us.i.posthog.com` or `eu.i.posthog.com` | US |
| `POSTHOG_EVENT_NAME` | Event name in PostHog (e.g. `'daily_log'`) | `'EVENT_NAME'` |
| `LLM_MODEL` | Groq model that supports [strict JSON schema output](https://console.groq.com/docs/structured-outputs) and the configured reasoning effort | `'openai/gpt-oss-120b'` |
| `JOURNAL_DRIVE_ROOT_ID` | Optional Drive folder ID for year folders, each with a `Daily logs` subfolder | Empty searches the accessible Drive by exact Doc title |
| `METADATA_BACKFILL_START` | First journal date to repair, in `YYYY-MM-DD` format | Empty until set |
| `METADATA_BACKFILL_END` | Last journal date to repair, in `YYYY-MM-DD` format | Today in the script time zone |
| `ECHO_INTERVAL_DAYS` | Days between echo emails | `4` |
| `ECHO_ANCHORS_MONTHS` | Months-ago to echo | `[1, 3, 6, 12]` |

> Secrets (API keys/tokens) go in **Script Properties** — see Step 3. Everything in this table is hardcoded in `Code.gs` and ignored if added as Script Properties.

Echoes email goes to the Google account running the script. Override by editing `recipient` in `echoesDigest`.

### 3. Set secrets (Script Properties)

In Apps Script: **Project Settings** (gear icon) → **Script properties** → add the ones you want.

| Property | Required for | How to get |
|---|---|---|
| `GITHUB_TOKEN` | GitHub sync | [Create a fine-grained token](https://github.com/settings/personal-access-tokens/new) with `Contents: read & write` scope on your target repo |
| `GROQ_API_KEY` | LLM tagging and Echoes highlights | [Groq Console → API Keys](https://console.groq.com/keys) |
| `POSTHOG_API_KEY` | PostHog events | [Project settings → Project API key](https://posthog.com/docs/api#how-to-find-your-api-key) |
| `POSTHOG_PROJECT_ID` | Preview and repair of historical metadata | Your numeric PostHog project ID |
| `POSTHOG_PERSONAL_API_KEY` | Finding existing event IDs during historical repair | [Personal API key](https://posthog.com/docs/api#personal-api-keys) with the `query:read` scope and access to the project |

Daily sync uses the project API key for event capture. Historical repair also uses the personal API key to look up the original event IDs.

### 4. Set up your Google Doc ⚠️ highest-friction step

The script needs a specific naming convention to pick up dates correctly. Get this wrong and `dailyRun` silently finds nothing.

**Doc name** — exactly `Mmm daily log YYYY`. Three-letter month, lowercase "daily log", four-digit year.

✅ `May daily log 2026`
✅ `Dec daily log 2025`
❌ `May 2026 logs` · `daily log May 2026` · `May daily log` (no year)

**Year** comes from the Doc name. **Month + day** come from the tab title. The daily job calculates each target date in the Apps Script project time zone, so a lookback that crosses January 1 reads Docs from both years.

To scope the lookup to one Drive tree, set `JOURNAL_DRIVE_ROOT_ID` to the parent folder ID. Use this layout, with the same structure each year.

```text
Reflections/
  2026/Daily logs/Dec daily log 2026
  2027/Daily logs/Jan daily log 2027
```

Put each new monthly Doc in that year's `Daily logs` folder. The script picks the folder and Doc from the date without an annual configuration change. The metadata repair dates only affect the one-off repair functions.

**Tab title** — must contain a month + day, anywhere in the title. The script matches:

```
(Jan|Feb|...|Dec OR January|February|...|December) <day>
```

✅ `May 12 - Coffee with Alex` → May 12
✅ `May 12` → May 12
✅ `Tuesday, May 12 — gym day` → May 12
✅ `May 12: trip planning` → May 12
❌ `12 - some title` (no month name)
❌ `05/12 - notes` (numeric date)
❌ `journal entry` (no date at all — skipped silently)

**Filename slug** — what comes after the date prefix (`Mmm DD - `, `Mmm DD: `, etc.) becomes the slug. So tab title `May 12 - Coffee with Alex` → file `2026/05/2026-05-12--coffee-with-alex.md`.

**Nested tabs** — supported. If you organize by week or theme inside a month Doc, child tabs get flattened and parsed the same way.

Already have Docs in a different format? Rename them, or edit `findAllLogDocs_` and `parseDateFromTitle_` to match yours.

### 5. Authorize and test

In the Apps Script editor:

1. Select function `testAuth` from the dropdown → **Run** → grant permissions on first run
2. Check **Execution log** for `GitHub: OK` and `Groq: OK`. The Groq check uses a synthetic entry.
3. Run `dailyRun` to sync yesterday's tab, or `backfillAll` to process every Doc you have

### 6. Install triggers (so it runs itself)

Run these once each from the Apps Script editor:

- `installDailyTrigger` — `dailyRun` every day at 9am
- `installEchoesTrigger` — `echoesDigest` every 4 days at 8am
- `installSentimentTrigger` — `generateSentimentReport` every Sunday at 2am (optional; needs GitHub)

### 7. Import existing markdown into PostHog

If you already have months of synced markdown and want them as PostHog events:

```
Run function: backfillPosthog
```

This walks the GitHub repo and imports one event per file, dated to the journal entry. Use it when importing markdown with no corresponding PostHog events.

### 8. Repair missing metadata in GitHub and PostHog

Set `METADATA_BACKFILL_START` and optionally `METADATA_BACKFILL_END`. Both bounds are inclusive journal dates. Set the two PostHog query properties as well as the capture key from Step 3.

1. Run `previewMetadataBackfill` to count files and events that need work.
2. Run `backfillMissingMetadata` to write the YAML frontmatter and replay the matching events with their original identifiers and timestamps.
3. After PostHog processes the events, run the preview again and check that the three counts are zero. A repair that reaches its time budget or Groq rate limit can be run again after the reported wait.

The repair uses existing tags when they match the journal body. PostHog eventually deduplicates the replay and retains the enriched event. The replay preserves the existing properties, updates metadata fields, and omits instructions that change person profiles.

## Optional integrations

GitHub is **required** — it's the storage layer. Everything below is optional and soft-skipped when its key/trigger is missing.

| Integration | Skip by | Effect |
|---|---|---|
| **LLM tagging** | Skip `GROQ_API_KEY` | Journal bodies still sync to GitHub. Event capture waits for tags, and Echoes uses the full text. |
| **PostHog** | Not setting `POSTHOG_API_KEY` | No events emitted; everything else works |
| **Echoes email** | Don't run `installEchoesTrigger` | No digests sent |
| **Sentiment report** | Don't run `installSentimentTrigger` | No `reports/sentiment.html` |

## Entry points

| Function | When |
|---|---|
| `testAuth` | Sanity-check GitHub + LLM key |
| `dailyRun` | Scan recent entries (triggered daily) |
| `backfillAll` | Re-process every Doc you have |
| `echoesDigest` | Send the echoes email (triggered every 4 days) |
| `backfillPosthog` | One-off import from GitHub into PostHog |
| `previewMetadataBackfill` | Count files and events needing repair |
| `backfillMissingMetadata` | Repair missing metadata in GitHub and PostHog for the configured dates |
| `generateSentimentReport` | Rebuild `reports/sentiment.html` (triggered weekly) |

## Frontmatter shape

Each synced markdown file starts with:

```yaml
---
mood: 7
emotions: [curious, productive, peace]
emotion_scores:
  curious: 8
  productive: 7
  peace: 6
people: [alex, sam]
activities: [coding, walk, reading]
themes: [side-projects, focus]
summary: Built the sync pipeline end-to-end and went for an evening walk.
---
```

## Notes

- Daily event delivery keeps pending IDs in Script Properties so a retry can reuse them. Historical repairs reuse IDs returned by the PostHog query.
- The Apps Script trigger UI only shows "Daily" — interval-based triggers like "every 4 days" exist programmatically but the UI rounds them visually. Use the `installEchoesTrigger` function to set them; don't recreate via the UI.

---

Built by [sidjainn](https://github.com/sidjainn) — [sidjainn.github.io](https://sidjainn.github.io)
