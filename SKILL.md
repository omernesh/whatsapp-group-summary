---
name: whatsapp-group-summary
description: Daily WhatsApp group digest — pull a 24h window of messages from Lextrove, summarize in the group's language with a dated header, deliver to any chat. Template: no secrets, no hardcoded names.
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

## Runtime configuration

| Variable | Example | Notes |
|---|---|---|
| `GROUP_NAME` | `הקבוצה המשפחתית` | Display name — used in the header AND for `resolve_entity` |
| `GROUP_JID` | `972501234567-9876543210@g.us` | From `resolve_entity` → `identifier`; pass as `chat_id` (example, not real) |
| `WINDOW_HOURS` | `24` | Summary window (default 24) |
| `SUMMARY_LANGUAGE` | `he` | Group's language; summary MUST be written in it |
| `DELIVERY_TARGET` | `telegram:<chat_id>[:thread_id]` | Where the summary is delivered |
| `MIN_MESSAGES` | `15` | Skip if fewer messages in window (wa_llm rule) |

## Pipeline

1. **Resolve** — `resolve_entity(entity_type="group", query=GROUP_NAME)` → use the returned `identifier` as the JID. If not found, try alternate spellings (Hebrew/English).
2. **Pull** — `list_messages(chat_id=GROUP_JID, from=<now - WINDOW_HOURS>, to=<now>, limit=100, session="all")`. Use `list_messages`, NOT `search_messages` — the latter needs a topic query and is flaky with Hebrew.
3. **Build the transcript** — one line per message, chronological:
   - `HH:MM <sender_name>: <body>`
   - Media messages: `<sender_name>: [image|video|sticker|document]`
   - Reactions: append ` · Reaction: ❤️` when `reaction_text` is present
   - Skip messages with `is_deleted=true` (revoked); keep everything else, including the owner's own messages (they add context)
4. **Render the prompt** — fill `templates/summary_prompt.md` with `GROUP_NAME`, `DATE` (DD.MM.YYYY, local), `WINDOW_HOURS`, `SUMMARY_LANGUAGE`.
5. **Generate** — run the prompt against the model. Output ONLY the summary text (header + body).
6. **Deliver** — send to `DELIVERY_TARGET`. Include nothing else (no preamble, no "here's your summary").

## Output format

```
סיכום של 24 השעות האחרונות בקבוצה "<GROUP_NAME> <DD.MM.YYYY>"

**<topic header>** - <casual retelling with @Name tags, short quotes, light emoji>

**<topic header>** - ...
```

- Header is exactly: `סיכום של {WINDOW_HOURS} השעות האחרונות בקבוצה "{GROUP_NAME} {DATE}"` (adapted per language)
- Body: topics as bold headers, each a short paragraph; tag people as `@DisplayName`; weave in 1-2 short quotes where they add flavor; light emoji
- Casual, like a friend summarizing — not a corporate report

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
- **Never use `search_messages` for the dump** — FTS needs ≥2 chars and Hebrew hybrid search can fail. `list_messages` with `from`/`to` is the reliable path (verified 2026-08-22).
- **Lextrove is slow** — calls can take 1-5 min. In cron, keep the window tight (limit 100) and don't fan out to many groups per run.
- **Check `total_count` / `has_more`** — if the window exceeds the page, paginate with `cursor` or shrink the window.
- **Media messages have `body: null`** — don't drop them; render `[image]`/`[video]` etc. from `message_type`.
- **Reactions arrive as separate messages** (`message_type: reaction`) with `reaction_text` — fold them onto the quoted message rather than treating them as standalone lines, or render as their own short line.
- **Same language as the group, always** — a Hebrew group gets a Hebrew summary even if the requester writes in English.
- **This skill is public** — no secrets, no real group names, no phone numbers. All config at runtime.
