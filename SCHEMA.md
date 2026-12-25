# Post format

`posts/index.json` is an array, newest first, of the post fields below minus `content`, `faqs` and `sources`.

`posts/<slug>.json`:

| field | type | notes |
|---|---|---|
| slug | string | lowercase, hyphens, matches the file name |
| title | string | under 65 characters when possible |
| description | string | 140 to 160 characters |
| date | string | YYYY-MM-DD, Mountain Time |
| updated | string? | YYYY-MM-DD |
| kind | "ai-news" or "business-teardown" | |
| tags | string[] | 2 to 5 |
| readingTime | number | words / 220, rounded |
| business | object? | teardown only: name, type, city, state, url |
| summary | string[] | 2 to 4 plain sentences that answer the title first |
| content | string | Markdown body (## and ### headings, no #) |
| faqs | {q, a}[]? | 0 to 5 |
| sources | {title, url}[] | every fact in the post traces to one of these |
