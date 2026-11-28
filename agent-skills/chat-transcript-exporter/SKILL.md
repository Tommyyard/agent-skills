---
name: chat-transcript-exporter
description: Export or summarize a conversation into a clean, structured two-way chat transcript, asking first whether the user wants direct inline text or a downloadable two-column chat-style PDF file (user messages aligned right, AI responses aligned left, mimicking a modern AI chat interface). Use when the user asks to save, export, crop, or share a discussion or Q&A session for someone else to read, or asks for a chat-bubble formatted transcript.
---
# Chat Transcript Exporter

Export selected parts of a conversation into a clean, readable transcript formatted like a modern two-way AI chat interface (user bubbles on the right, assistant bubbles on the left when rendered as PDF, or clearly labeled sequential turns when output as text) so the user can easily share discussions with friends or teammates.

## When to Use

- The user asks to turn the current conversation or a specific range of messages into a shareable reference or downloadable file.
- The user explicitly requests a two-sided chat layout (user on the right, AI on the left) mimicking the Gemini chat UI.
- The user specifies a start or end cutoff point (for example, "crop up to this point" or "start from topic X").

## Workflow Steps

1. **Clarify Output Format First**
   - Before generating the final output, ask the user briefly whether they want the transcript delivered as **direct inline text** (copy-pasteable in chat) or as a **downloadable PDF file** (with two-column chat bubbles), unless the user already explicitly specified their preferred format in the current prompt.
   - Wait for the user's choice before generating the file or full transcript.

2. **Determine Scope and Cutoff**
   - Identify the exact start and end turns requested by the user.
   - Exclude unrelated meta-chatter, scheduling confirmations, or troubleshooting noise outside the requested topic range unless asked to include everything.
   - Keep the wording of both user questions and assistant answers faithful to the original exchange while cleaning up broken formatting or dangling UI tags.

3. **Deliver in the Chosen Format**
   - **If Direct Text:** Output a clean, well-structured Markdown transcript with a concise header (title, date, 1-sentence context note) followed by clearly labeled sequential turns (`**Kamu:**` and `**Gemini:**`) separated by horizontal rules, preserving lists, tables, code blocks, and links.
   - **If PDF File:**
     - Create a concise document header containing the discussion title, date, and a brief 1-sentence context note for the reader.
     - Render each turn sequentially as distinct chat bubbles:
       - **User messages:** Right-aligned bubble (max width ~72%), subtle accent background (soft blue/indigo tint), dark readable text, with a small sender label ("Kamu" / "User").
       - **Assistant messages:** Left-aligned bubble (max width ~82%), neutral light card background with subtle border, clean typography, with a small sender label ("Gemini").
     - Preserve structured elements inside assistant bubbles cleanly: headings, bullet lists, numbered steps, tables, inline code, and clickable URLs.
     - Build clean HTML/CSS and render it to a `.pdf` file with `break-inside: avoid` on small bubbles/tables, proper margins, page numbers, and word-wrapping on long URLs/code.
     - Name the file descriptively in lowercase with underscores (e.g., `diskusi_topik_ai.pdf`), present the attachment, and confirm in 1-2 sentences which section was included.

## Gotchas

- **Do not skip the format question:** Always ask whether the user wants direct text or a PDF file first unless they explicitly stated one in the same turn.
- **Long URLs and code snippets overflowing bubbles:** Always apply `overflow-wrap: break-word` and `word-break: break-word` on links and code blocks inside PDF bubbles so they never clip past the page margin.
- **Giant single bubbles across page breaks:** If an assistant response is very long, allow natural page breaks between paragraphs or sections rather than forcing `break-inside: avoid` on the entire outer bubble, which would leave huge blank gaps at the bottom of pages.
- **Accidental inclusion of meta-turns:** Double-check the user's crop instruction so the turns requesting or confirming the export itself are not accidentally appended inside the exported chat transcript.