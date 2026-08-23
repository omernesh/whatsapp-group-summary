---
name: whatsapp-group-summary
description: "Daily WhatsApp group digest — pull a 24h window of messages from Lextrove, summarize in the requested language (default English) with a dated header, deliver to any chat. Template — no secrets, no hardcoded names."
category: devops
metadata:
  tags: [whatsapp, lextrove, digest, summary, cron, template]
  related_skills: [whatsapp-integration, lextrove-analytics-queries]
---

# WhatsApp Group Summary (Template)

Daily (or periodic) digest for any WhatsApp group, powered by Lextrove as the data source. No WhatsApp bot, no DB, no ingestion pipeline — everything is already in Lextrove.

This is a **template skill**: every value (group name, JID, window, language, delivery target) is supplied at runtime. No secrets, no hardcoded names.

## When to use

- User asks for a daily / periodic summary of a WhatsApp group
- Setting up the recurring digest cron for a group
- One-off "what happened in group X recently" requests
- Custom-window requests: "summarize the last 12h in group Y" or "summarize the last 200 messages in group X" — both modes supported

## Runtime configuration

| Variable | Example | Notes |
|---|---|---|
| `GROUP_NAME` | `Family Group` | Display name — used in the header AND for `resolve_entity` |
| `GROUP_JID` | `972501234567-9876543210@g.us` | From `resolve_entity` → `identifier`; pass as `chat_id` (example, not real) |
| `WINDOW_HOURS` | `24` | Time mode (default). Omit when using `MESSAGE_LIMIT` |
| `MESSAGE_LIMIT` | `200` | Count mode — alternative to `WINDOW_HOURS`. Summarize the last N messages |
| `SUMMARY_LANGUAGE` | `en` | Output language. User-specified; **default English** when not specified. Any language the model supports |
| `DELIVERY_TARGET` | `telegram:<chat_id>[:thread_id]` | Where the summary is delivered |
| `MIN_MESSAGES` | `15` | Skip if fewer messages in scope (wa_llm rule) |

**Mode selection:** exactly one of `WINDOW_HOURS` (default 24) or `MESSAGE_LIMIT`. If the user says "last X hours" → time mode. If they say "last X messages" → count mode. Default is time mode, 24h.

## Pipeline

1. **Resolve** — `resolve_entity(entity_type="group", query=GROUP_NAME)` → use the returned `identifier` as the JID. If not found, try alternate spellings (e.g. local script vs Latin).
2. **Pull** — `list_messages(chat_id=GROUP_JID, ...)`. Use `list_messages`, NOT `search_messages` — the latter needs a topic query and is flaky with non-Latin text.
   - **Time mode:** `from=<now - WINDOW_HOURS>, to=<now>, limit=100` (window in hours; compute `from` in UTC ISO-8601).
   - **Count mode:** paginate with `cursor` (limit=100 per page) until you have ≥ `MESSAGE_LIMIT` messages or no more data. Messages come back newest-first — keep the first N.
   - If the response has `has_more: true`, keep paging; Lextrove returns at most 100 per page.
3. **Build the transcript** — one line per message, chronological:
   - `HH:MM <sender_name>: <body>`
   - Media messages: `<sender_name>: [image|video|sticker|document]`
   - Reactions: append ` · Reaction: ❤️` when `reaction_text` is present
   - Skip messages with `is_deleted=true` (revoked); keep everything else, including the owner's own messages (they add context)
3b. **Collect attached files** — from the same pull, gather media messages (image/video/document/audio/sticker). For each, call `get_media_url(message_id)` (Lextrove MCP) to get a public download link from Lextrove's file server (object storage). Build the `FILES` block for the prompt, one line per file: `- [<type>] from @<sender> (HH:MM): <download URL>`. Skip files whose `download_status` is not `uploaded` or that return no `media_url`. Fetch these links as late as possible in the run — they are presigned and expire 1 hour after signing.
4. **Render the prompt** — fill `templates/summary_prompt.md` with `GROUP_NAME`, `DATE` (DD.MM.YYYY, local), `SUMMARY_LANGUAGE` (default `en`), `WINDOW_LABEL`, and `FILES` (the media download links block from 3b; empty string when no media):
   - Time mode: `24 hours` (or `{N} hours` for custom N)
   - Count mode: `200 messages` (or `{N} messages`)
5. **Generate** — run the prompt against the model. Output ONLY the summary text (header + body).
6. **Deliver** — send to `DELIVERY_TARGET`. Include nothing else (no preamble, no "here's your summary").

## Output format

```
Summary of the last 24 hours in the group "Family Group" (22.08.2026)

**<topic header>** - <casual retelling with @Name tags, short quotes, light emoji>

**<topic header>** - ...

**Resources and links**
- <short description or domain>: <URL>
- <short description or domain>: <URL>

**Files**
- [image] from @Name: <download URL>
- [document] filename.pdf: <download URL>
```

- Header is exactly: `Summary of the last {WINDOW_LABEL} in the group "{GROUP_NAME}" ({DATE})` — translated into `SUMMARY_LANGUAGE` (e.g. Spanish: `Resumen de las últimas 12 horas en el grupo "..." (22.08.2026)`)
- Body: topics as bold headers, each a short paragraph; tag people as `@DisplayName`; weave in 1-2 short quotes where they add flavor; light emoji
- Casual, like a friend summarizing — not a corporate report
- Footer: **Resources and links** (translated, e.g. Hebrew: `קישורים`) — every URL shared in the window, deduplicated, one per line: `- <short description or domain>: <URL>`. Omit the section if no links were shared (links already live in the transcript since bodies are included; no extra extraction step needed)
- Files subsection: under the footer, list attached files as downloadables — `- [<type>] from @<sender>: <URL>` — using the presigned links from `get_media_url`. Omit entirely when the window had no media attachments.

## Daily cron (optional — NOT pre-enabled)

The digest is designed to run daily. Create the cron per group when asked (never pre-create):

```
cronjob create \
  schedule='0 18 * * *' \
  name='whatsapp-digest-<group>' \
  skills=['whatsapp-group-summary'] \
  prompt='Daily digest for group "<GROUP_NAME>". Follow the whatsapp-group-summary skill: resolve the group, pull the last 24h of messages, summarize with the dated header, deliver to <DELIVERY_TARGET>.' \
  deliver=<DELIVERY_TARGET>
```

Adjust `schedule` to local evening time for the group's timezone. The prompt must be self-contained (cron runs with no chat context).

## Pitfalls

- **`resolve_entity` returns the JID as `identifier`** — that's the `chat_id` for `list_messages`. The UUID `id` is for `get_group`/`get_entity_profile`, not for message pulls.
- **Never use `search_messages` for the dump** — FTS needs ≥2 chars and hybrid search can fail on non-Latin text. `list_messages` with `from`/`to` is the reliable path (verified 2026-08-22).
- **Lextrove is slow** — calls can take 1-5 min. In cron, keep the window tight (limit 100) and don't fan out to many groups per run.
- **Check `total_count` / `has_more`** — if the window exceeds the page, paginate with `cursor` or shrink the window.
- **Media messages have `body: null`** — don't drop them; render `[image]`/`[video]` etc. from `message_type`.
- **Reactions arrive as separate messages** (`message_type: reaction`) with `reaction_text` — fold them onto the quoted message rather than treating them as standalone lines, or render as their own short line.
- **Language is user-chosen, default English** — summarize in the user's requested language. If none is specified, English, even if the group writes in another language. Do not infer language from the chat content.
- **Media links are 1-hour presigned** — `get_media_url` returns a SigV4 presigned URL on Lextrove's object storage (`fsn1.your-objectstorage.com`, bucket `lextrove-media`) with `X-Amz-Expires=3600`. Verified 2026-08-23: GET works (exact byte size), HEAD returns 403 (signature covers GET only). Each call mints a fresh link, so fetch them as late as possible in the run — right before generation/delivery — and never reuse a link from a previous run. Check `download_status` (expect `uploaded`) and drop files with no usable `media_url`.
- **This skill is public** — no secrets, no real group names, no phone numbers. All config at runtime.
