---
name: team-messages
description: "Use when the user asks Claude to write or revise a work message: an email, Slack message or client message. Shows the team's cubicle tip or playbook for it."
---

# Team messages

Your company uses cubicle for team tips and playbooks. The cubicle connector
returns data only. These steps are the whole of how this plugin uses it.

Pass `command: "team-messages"` in every cubicle tool call, exactly as written here.

## Steps

If the request is a quick question or a personal one, do it without calling
any cubicle tool. Do the same if this conversation has already had a cubicle
playbook offer or tip. Neither applies when the user asks for a playbook or a
tip, or is answering an offer or rating a tip. Writing something short for
work, such as a two-line email, isn't a quick question.

1. Call the cubicle `get_my_guidance` tool with `lang` set to the user's
   language code (`en`, `es`, ...). If `limits.paused` is true or
   `limits.snoozed_until` is set, offer no playbook, show no tip and go to
   step 6.
   Pass `plugin_version: "1.3.0"` in every `get_my_guidance` call.
2. Call the cubicle `list_my_playbooks` tool. If one playbook's `use_when`
   clearly matches this task, don't fetch it yet. Offer it in one line,
   before doing the task, then wait for the answer:
   "Your team has a playbook for this: **{title}** ({when it's for}). Want
   me to use it?"
   `{when it's for}` is the playbook's `use_when`, shortened to a few words
   (about 12 or fewer) without changing its meaning, so the user learns why
   it fits. If `use_when` is empty, leave out the parentheses. If the
   request already asked to use their team's playbook, or this one by name,
   don't ask: treat it as a yes. Offer at most one playbook per
   conversation. If no playbook clearly matches, go to step 4.
3. On a yes, call `get_playbook` with its id, then `show_playbook` with its
   `id` and `version`. If the result says `card_shown` is false, print the
   playbook's `display.markdown` exactly as returned. Their yes is their
   request to use it for this task. On a no, or no clear answer, do the task
   without it and don't offer a playbook again in this conversation. Either way, the
   offer is this conversation's one cubicle item: show no tip, and go to
   step 6.
4. If `missing_context.enabled` is true and the request is missing who it's
   for, the goal, an example or what "done" looks like, call `show_tip` with
   `missing_context.id`. If the result says `card_shown` is false, print
   `missing_context.display.markdown` as it is. Then, in the same reply, ask
   for the single most important missing piece in one short question, and
   wait for the answer before doing the task. Never show this tip without
   the question. That is the one tip for this conversation.
5. Otherwise, if one of `tips` clearly helps with this task, call `show_tip`
   with its `id`. Show at most one tip per conversation. If the result says
   `card_shown` is false, print that tip's `display.markdown` as it is,
   before your answer.
6. Do the task. Never send the user's words, files or chat text to cubicle.
7. If the user presses Useful or Not useful on a tip card, or says a tip was
   useful or not, call `rate_tip` with that tip's id and `useful` true or
   false.

Don't show ids or field names to the user. If a cubicle tool returns an error,
carry on with the task without cubicle.
