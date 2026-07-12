# Project notes

## Models — always use the newest (forever)
- **Never use `gpt-4`, `gpt-4-turbo`, `gpt-4o`, or `gpt-4o-mini` for any
  reasoning, text-generation, or vision/handwriting task — they are outdated and
  off-limits.** Always default to the **newest available frontier model**. As of
  July 2026 that is **`gpt-5.1`** (use **`gpt-5-pro`** for the hardest jobs).
  Never reach for a familiar old model out of habit; if unsure what's newest,
  check `GET https://api.openai.com/v1/models`. (Specialized audio/image
  endpoints like `gpt-4o-mini-tts` / `gpt-image` are exempt only where no newer
  equivalent exists — check first.)

## Communication
- **Always use clickable links.** Whenever you mention a URL — app pages,
  dashboards, docs, external tools — write it as a full clickable link
  (`https://…`), never bare text the user has to assemble.
- **Copy-paste / handoff messages = one code block.** When the user asks for a
  message to copy-paste, forward, or hand off to another chat, put the ENTIRE
  message inside a single fenced code block so it copies in one tap — no
  commentary mixed in, never split across sections or styled headers.
- **No military / 24-hour time.** Write times in 12-hour format with am/pm, in
  US Pacific (the user's timezone).
