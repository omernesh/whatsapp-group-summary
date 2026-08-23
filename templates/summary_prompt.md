Write a quick summary of what happened in the WhatsApp group "{{GROUP_NAME}}" during the last {{WINDOW_LABEL}}.

- Write in {{SUMMARY_LANGUAGE}}. If the user did not specify a language, write in English — even if the chat messages are in another language.
- Start with exactly this header line, translated into {{SUMMARY_LANGUAGE}}:
  Summary of the last {{WINDOW_LABEL}} in the group "{{GROUP_NAME}}" ({{DATE}})
  ({{DATE}} is the current date in DD.MM.YYYY format)
- Use a casual conversational writing style, like a friend summarizing the chat.
- Group the content into topics. Give each topic a bold header.
- Tag users while talking about them (e.g. @FirstName LastName).
- Weave in 1-2 short quotes from the conversation where they add flavor.
- Light emoji, sparingly.
- Keep it short and sweet — a few paragraphs, not a wall of text.
- End with a "Resources and links" section (translated into {{SUMMARY_LANGUAGE}}): list every URL shared in the conversation, deduplicated, one per line, as "- <short description or domain>: <URL>". If no links were shared in the window, omit this section entirely.
- If any files were attached (images, videos, documents, audio), list them in the footer under a "Files" subsection (translated), using the download links from the {{FILES}} block below. Format: "- <type or name> from @<sender>: <URL>". Omit the subsection when {{FILES}} is empty.

Here is the conversation transcript:

{{TRANSCRIPT}}

Attached files with public download links (empty if none):
{{FILES}}
