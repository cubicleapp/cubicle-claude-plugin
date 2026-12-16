---
name: progress
description: "Shows your assigned training and due dates, next drill, team goal and replies from your team lead. Use only when the user asks for it, for example by typing /cubicle:progress."
disable-model-invocation: true
---

# cubicle progress

Shows the person's training, next drill, team goal and requests. Nothing they
say is sent to cubicle.

1. Call the cubicle `get_my_progress` tool with `command: "progress"`, exactly as
   written here.
2. If `on_team_plan` is false, say `message` in your own words, in one or two
   sentences, and stop.
3. Otherwise reply briefly, in this order, leaving out any part that is empty:
   - **Assigned training**: each one with its due date; flag `overdue` ones
     and mark `done` ones as done.
   - **Next drill**: `title` and `minutes`, with `url` as a link ("Start it in
     cubicle"). Say it is assigned if `required` is true.
   - **Team goal**: `title`, where the team is now (`team_now`), the
     `target` and `target_date`. `status`: `on_pace` is "on pace", `behind`
     is "behind", `new` is "just started". These are the team's numbers, not
     the person's.
   - **Your requests**: only if there are any: what they asked (short), and
     the team lead's `reply` if there is one, or "waiting for a reply".
4. End with one sentence saying they can type `/cubicle:drill` for their next
   drill or `/cubicle:ask-lead` to ask their team lead something.

Never show ids, field names or raw tool output. Don't add tips here. If the
tool returns an error, say what it says in plain words.
