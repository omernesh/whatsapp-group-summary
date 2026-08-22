# whatsapp-group-summary

A template Hermes skill for daily WhatsApp group digests — powered by [Lextrove](https://lextrove.com) as the data source. No WhatsApp bot, no database, no ingestion pipeline: if the group is already indexed in Lextrove, this skill summarizes it.

## What it does

Pulls the last 24h (configurable) of messages for a group from Lextrove, renders a timestamped transcript, and asks the LLM to produce a casual, topic-grouped summary **in the language you choose** (default: English), with a dated header and `@Name` tags.

Example output header:

```
Summary of the last 24 hours in the group "Family Group" (22.08.2026)
```

## Why a template?

This repo is deliberately generic — **no secrets, no hardcoded group names, no phone numbers**. Every value (group name, JID, window, language, delivery target) is supplied at runtime by the agent or the cron prompt. Summaries default to English; ask for any language and the output (including the header) is written in it. Fork it, install it, point it at any group.

## Install

```bash
git clone https://github.com/<you>/whatsapp-group-summary.git
ln -sfn "$PWD/whatsapp-group-summary" ~/.hermes/skills/whatsapp-group-summary
```

Requires a Hermes installation with the Lextrove MCP server configured (for the `resolve_entity` and `list_messages` tools).

## Usage

Ask your agent: *"summarize the last 24 hours in group X"* — the skill resolves the group, pulls the messages, and produces the summary.

### Daily cron

The skill documents an optional daily cron recipe (evening schedule, per group). It is **not pre-enabled** — create it per group when you want it:

- schedule: `0 18 * * *` (local evening)
- skill: `whatsapp-group-summary`
- prompt: self-contained, naming the group and delivery target
- deliver: your preferred channel

## Files

```
SKILL.md                      # the skill definition + runbook
templates/summary_prompt.md   # LLM prompt (header, style, transcript slot)
README.md                     # this file
```

## License

MIT — steal it, adapt it, ship it.
