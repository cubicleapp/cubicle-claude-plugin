---
name: ask-lead
description: "Sends a short question or request to your team lead through cubicle, after showing you the exact text and getting your yes. Use only when the user asks to contact their team lead, for example by typing /cubicle:ask-lead."
disable-model-invocation: true
---

# Ask my team lead

This is the only place the person's own words go to cubicle. Be careful
with them.

1. **Work out the kind**: `training_request` (they want training on
   something), `tip_feedback` (about a cubicle tip), otherwise `question`.
2. **Draft the text** from what they asked you to send, in their words, at
   most 500 characters. Never put in their prompts, files, chat content,
   or anything about this conversation they didn't ask you to send. If what
   they want to say is longer, shorten it and say so. If they haven't said
   what to send, ask them what they'd like to ask their team lead.
3. **Show it and ask**: show the exact text, quoted, and ask "Send this to
   your team lead? Your company's other cubicle admins and editors can read it
   too." Send only after a clear yes. If they change it, show
   the new text and ask again. If they say no, don't send anything.
4. **Send**: call the cubicle `send_request` tool with `kind`, the exact
   `text` they approved and `command: "ask-lead"`, as written here.
5. **Confirm** in one sentence, using the tool's `message` (it says where the
   reply will show). If `sent` is false, say `message` instead. If the tool
   returns an error, say what it says in plain words and don't retry
   silently.

Never show ids or field names. Don't use this to send anything the person
didn't ask you to send.
