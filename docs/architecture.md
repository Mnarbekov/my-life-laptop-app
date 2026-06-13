# How it works

My Life is a laptop app. It doesn't capture things itself — records flow in from the tools I already use, and the app brings them together so I can search and review them.

```text
[Everyday tools]
  - Journal app entries and ideas
  - schedule, books and notes, meetings, people
        |
        v
[Private record files]
  - one simple file per entry, note, meeting, etc.
        |
        v
[My Life reads them into a local index]
  - parses and organises the records on my laptop
        |
        v
[My Life app]
  - search and browse
  - schedule review
  - books, people, and meetings
  - simple insights and patterns
```

## A few design choices

1. **Records stay separate from the app.** My private files are the real source. The app builds its own local copy for searching, and can always rebuild it.
2. **Capture and review are different jobs.** The Journal app handles writing in the moment. My Life is where I come back to read, search, and reflect.
3. **One place, many modules.** Journal, ideas, people, meetings, schedule, books, and insights all live under one roof, so it feels like one tool.
4. **Local-first.** Personal context stays on my laptop, not on a public dashboard.

## The example records

The `examples/` folder shows the kinds of records the hub reads — journals, ideas, people, meetings, books, and schedule — all made up. `examples/SCHEMA.md` explains what each record type contains.
