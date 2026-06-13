# My Life — Example Data: Schema Reference

> **SYNTHETIC DATA DISCLAIMER**
> Every record in this `examples/` directory is entirely fabricated.
> No real people, places, organisations, meetings, or events are represented.
> People records use generic names (Alex Demo, Sam Example, Jordan Trial, Casey Sample).
> Book titles are real public knowledge; all notes about them are invented.
> This data exists solely to illustrate file shape for the showcase README.

---

## Storage model

The desktop app (Tauri + Svelte) reads source files stored in **OneDrive** under `Apps/Journal PWA/`. The app maintains a local SQLite projection (`journal.db`) that is rebuilt on demand from those files. **The files are the source of truth** — `journal.db` is a disposable cache.

All Markdown files use a **YAML frontmatter block** (`---` delimiters) followed by a Markdown body. JSON files (schedule) are standalone documents.

---

## 1. Journals — `journals/YYYY-MM-DD.md`

A single journal entry per file. Filename is the local capture date.

| Frontmatter field | Type | Notes |
|---|---|---|
| `schema_version` | integer | Format version; currently `2` |
| `id` | UUID v4 string | Unique across all record kinds |
| `captured_on` | `YYYY-MM-DD` | Local date (may differ from `created_at` UTC) |
| `created_at` | ISO 8601 UTC | File creation time |
| `updated_at` | ISO 8601 UTC | Last edit time |
| `source` | `phone \| laptop \| import` | Where the entry was written |
| `tags` | string list | Hierarchical slugs, e.g. `work/reflection` |
| `mood` | integer 1–5, nullable | Optional mood rating |

Body: free-form Markdown. No required headings.

---

## 2. Ideas — `ideas/YYYY-MM-DD.md`

One idea capture per file. Ideas require a title; journals do not.

| Frontmatter field | Type | Notes |
|---|---|---|
| `schema_version` | integer | Currently `2` |
| `id` | UUID v4 string | |
| `captured_on` | `YYYY-MM-DD` | |
| `created_at` | ISO 8601 UTC | |
| `updated_at` | ISO 8601 UTC | |
| `source` | `phone \| laptop \| import` | |
| `title` | string, required | Short label for the idea |
| `tags` | string list | |

Body: Markdown. Typically includes a description, rationale, and next action.  
Revisions (edits) are stored as append-only rows in the `idea_revisions` projection table — the file always holds the current version.

---

## 3. Schedule — `schedule/YYYY-MM-DD.json`

One JSON file per day containing an array of one-off events for that date.

```jsonc
{
  "_disclaimer": "...",
  "date": "YYYY-MM-DD",
  "events": [
    {
      "id": "UUID",
      "category": "projects | family | personal | hobbies | health",
      "title": "string",
      "event_date": "YYYY-MM-DD",
      "start_time": "HH:MM | null",
      "duration_min": "integer | null",
      "owner": "string | null",
      "links_json": "[]",
      "source": "laptop"
    }
  ]
}
```

Recurring events are stored separately as cadence records (not shown in these examples) and expanded onto dates at query time.

---

## 4. People — `people/<slug>.md`

One file per person. Slug is a lowercase hyphenated identifier, e.g. `alex-demo.md`.

| Frontmatter field | Type | Notes |
|---|---|---|
| `schema_version` | integer | Currently `1` |
| `id` | UUID v4 string | |
| `display_name` | string | How the name appears in the UI |
| `person_group` | string | e.g. `colleague`, `friend`, `family` |
| `starred` | boolean | Pinned to top of people list |
| `cadence_days` | integer, nullable | How often to reconnect (days) |
| `created_at` | ISO 8601 UTC | |
| `updated_at` | ISO 8601 UTC | |

Body: freeform Markdown. Conventionally includes a **Notes** section (context, preferences) and a **Recent interactions** section with dated bullet points.

---

## 5. Books — `books/<slug>.md`

One file per book.

| Frontmatter field | Type | Notes |
|---|---|---|
| `schema_version` | integer | Currently `1` |
| `id` | UUID v4 string | |
| `title` | string | |
| `subtitle` | string, nullable | |
| `authors` | string list | Full author list |
| `primary_author` | string | Used for sorting |
| `status` | `read \| reading \| wishlist \| abandoned` | |
| `format` | `book \| ebook \| audiobook \| mixed`, nullable | |
| `isbn_13` | string, nullable | |
| `read_month` | `YYYY-MM` | Month reading was active or completed |
| `score` | integer 1–10, nullable | Personal rating |
| `language` | string, nullable | ISO 639-1 code |
| `created_at` | ISO 8601 UTC | |
| `updated_at` | ISO 8601 UTC | |

Body: Markdown reading notes. No required structure.

---

## 6. Meetings — `meetings/YYYY-MM-DD-<slug>.md`

One file per meeting. Filename combines the date and a short slug.

| Frontmatter field | Type | Notes |
|---|---|---|
| `schema_version` | integer | Currently `1` |
| `id` | UUID v4 string | |
| `title` | string | Meeting name |
| `event_date` | `YYYY-MM-DD` | |
| `category` | schedule category string | e.g. `projects`, `family` |
| `attendees` | string list | Generic names or roles; no real PII in examples |
| `duration_min` | integer, nullable | |
| `created_at` | ISO 8601 UTC | |
| `updated_at` | ISO 8601 UTC | |

Body: Markdown. Conventional sections: **Agenda**, **Key decisions**, **Actions** (table), **Notes**.

> Note: Meetings are an extension of the schedule domain. The `ScheduleEvent` type in the app covers one-off events; meeting notes add richer Markdown context to those events.

---

## Conventions across all types

- **IDs** are UUID v4. In examples they use a fake but consistent `a1b2c3d4-00NN-...` pattern for readability.
- **Dates** in examples are clustered in **April 2026** for consistency.
- **Tags** use slash-delimited hierarchical slugs: `domain/subcategory`.
- **Source field** is always `laptop` in these examples (vs `phone` or `import` in production).
- All timestamps are **UTC** (`Z` suffix); displayed dates are local (Sydney timezone in production use).
