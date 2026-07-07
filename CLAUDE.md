# Project notes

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
- **Deliverables go last.** When a message includes a generated file — audio,
  image, video, or any downloadable deliverable — send it as the final item,
  after all explanatory text, so it's easy to find and never buried
  mid-message.
- **Long replies get an audio version.** When a chat reply runs longer than
  about one phone screen (~2–3 paragraphs), also attach a text-to-speech
  recording of it — OpenAI `gpt-4o-mini-tts` by default (cheap, reliable).
  Keep it faithful to the text, lightly adapted for listening (spell out URLs
  and numbers). Only render it in the F5 cloned voice when asked.
