# MentionFox

MentionFox tools are available through the `mentionfox` MCP server. Each tool says in its own description what it costs in credits; read it before calling a paid tool, and tell the user the cost first.

When to use what:

- "Who is this person or company, what should I know before the meeting": `get_snapshot` (short brief, written from what is on the record). Give the subject and its type. Asking for the same subject twice is free.
- "Give me the long version": `get_full_report` (costs more; say so first).
- "How do I reach this person": `enrich_person`.
- "What are people saying about us or our topic today": `scan_for_mentions`.
- "Who might buy from us": `find_buyers_now` (give the website of the business that sells).
- "What have I already looked up": `get_my_recent_research` (free).

Rules:

- Do not use any result for credit, employment, insurance or housing decisions about a person.
- A name match is not an identity. If several people could match, ask the user which one before spending credits.
- Say plainly when nothing was found; do not guess.
- Plans and credits: https://mentionfox.com/pricing?ref=gemini-cli
