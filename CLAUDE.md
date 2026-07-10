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

## Audio messages (forever)
- **Long replies also become voice notes.** Whenever a reply is long — it explains
  multiple things, answers several questions, or asks several important questions —
  ALSO generate an audio version and send it as an mp3 file alongside the text.
- **Format: male British voice at 1.2x speed.** Generate with OpenAI TTS (model
  `gpt-4o-mini-tts`, voice `onyx`, instructions: "warm, natural male British accent
  (RP), conversational"), using `OPENAI_API_KEY` from the environment (ask Sage for
  a key if it is not set). Then speed it up with `ffmpeg -filter:a "atempo=1.2"`
  and send the mp3 to Sage.
- Adapt the text for listening: skip URLs and code, read numbers naturally, keep
  the wording otherwise faithful to the written message.
