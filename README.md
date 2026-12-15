# cubicle for Claude

Your team's cubicle tips and playbooks while you do work in Claude. When you
ask Claude for a kind of work your team has guidance for, such as a PRD, a
client email or a deck, Claude can offer your team's playbook for it,
asking you first and using it only if you say yes, or show one short tip,
before it answers.

Quick questions and personal requests get nothing from cubicle: the skills
only apply to work.

## How it works

The plugin has seven skills, one per kind of work. Each one says when it
applies. Claude chooses a skill only when your request matches it:

- `team-docs`: Use when the user asks Claude to write or revise a work document: a PRD, spec, memo or report. Shows the team's cubicle tip or playbook for it.
- `team-messages`: Use when the user asks Claude to write or revise a work message: an email, Slack message or client message. Shows the team's cubicle tip or playbook for it.
- `team-decks`: Use when the user asks Claude to outline, write or revise a slide deck or presentation for work. Shows the team's cubicle tip or playbook for it.
- `team-analysis`: Use when the user asks Claude to analyse work data: a table, spreadsheet, model or trend. Shows the team's cubicle tip or playbook for it.
- `team-research`: Use when the user asks Claude to summarise sources for work: research, literature or competitors. Shows the team's cubicle tip or playbook for it.
- `team-plans`: Use when the user asks Claude to make a work plan, decision or project breakdown. Shows the team's cubicle tip or playbook for it.
- `team-code`: Use when the user asks Claude to write, fix or review code for work. Shows the team's cubicle tip or playbook for it.

When a skill applies, Claude reads your team's playbooks and your tips from
cubicle. If a team playbook fits the task, Claude asks you in one line
whether to use it; nothing from the playbook is used unless you say yes.
If not, it may show one tip, or ask one short question when the request is
missing something important. At most one playbook offer or tip per
conversation. If your admin pauses cubicle in Claude for you, there are no
tips or playbook offers until they turn it back on; your progress and
requests to your team lead still work.

Three more commands are for when you want something from cubicle. Type:

- `/cubicle:progress`: your skill levels, team goal, assigned training, next
  drill and any replies from your team lead. cubicle works out the skill
  levels separately, from Claude conversation data your company's admin
  chooses to provide, such as a data export. The plugin and connector don't
  score you or read your chats. The levels are produced by AI (Claude), so they
  can be wrong. They're training aids. Your company's cubicle admins and editors
  can see your levels too.
- `/cubicle:drill`: your next drill, with a link to start it in cubicle.
- `/cubicle:ask-lead`: a short question or request to your team lead.
  Claude shows you the exact text first and sends it only after you say yes.
  Your company's other cubicle admins and editors can read it too.

There are no hooks or agents. What this plugin tells Claude to do is in the
skill text, which you can read in `skills/`. The connector supplies your
tips, your progress and your team's playbooks. A playbook is a set of steps
your team wrote: Claude gets one, and uses it for your task, only if you say
yes or ask for it. The one tool that sends your words, the ask-lead one, also says
in its own description to send only text you asked to send and approved.

## Your tips and playbooks stay current

Your team's tips and playbooks live in cubicle, not in this plugin. When your
team adds or changes one in cubicle, Claude sees it the next time a skill
applies. You don't need to reinstall anything.

Some tips and playbooks may be drafted from a Claude data export that your
company's admin uploads to cubicle. That happens in cubicle, not in this
plugin. Someone at your company who can edit tips or playbooks approves a
draft before Claude shows it to your team.

## What it reads and sends

- **Reads:** your tips, your team's playbooks, whether your admin has
  paused cubicle in Claude for you, and, when you ask
  about your progress or your next drill, your own progress.
- **Sends:** what's in the table below, which cubicle records. Also a code for
  the language you're writing to Claude in (such as `en` or `es`), when it looks
  up your tips and sometimes when it gets or shows a tip or playbook. The code
  only sets the language of the card's labels and buttons, and cubicle doesn't
  store it. It's separate from the language you choose in cubicle's settings. If
  your company has a privacy notice in cubicle, your plugin version, last
  active time, tips, playbooks, ratings and messages aren't recorded before you
  confirm it. Your sign-in, the log of tool calls (which doesn't name you) and
  the hourly count are. If your company has no notice, records start when you
  connect.
- **Never sends:** your prompts, files or chat text. Nothing you type goes
  to cubicle, except an ask-lead message you've seen and approved first.

| When | What cubicle records | Who sees it |
|---|---|---|
| Each time a skill looks up your tips | This plugin's version number, and the time as when you were last active (at most once a minute) | Your company's cubicle admins, on the Setup tab, to see who needs to update. Admins and editors see when you were last active. You, on your cubicle page |
| A tip card is shown | The tip's id, that it was shown, the time, and whether the tip was still a draft | Your company's cubicle admins and editors, as counts per tip and in each person's activity list. You, in your own activity |
| You press Useful or Not useful | The same, plus your rating | The same |
| A playbook card is shown | The playbook's id and version, and the time | The same, plus anyone who can edit playbooks, as uses per playbook and who used it |
| You ask Claude to send your team lead a message, for example with `/cubicle:ask-lead` | The text you approved (at most 500 characters), its kind (question, training request or tip feedback) and the time. Claude shows you the exact text first and sends it to your team lead only after you say yes | Your team lead and your company's other cubicle admins and editors, on the Requests page. You, in your progress |
| Each time Claude uses a cubicle tool | Your company, the tool, the name of the cubicle command in use (such as `team-docs` or `progress`), whether it worked, how long it took, this plugin's version and the time. Not your name, your email or anything you typed | cubicle's own staff, to fix problems and see which commands are used. Deleted after 30 days |
| You sign in to connect cubicle | Your email, the time, your IP address and your browser | cubicle's own staff, to keep accounts secure. Not deleted automatically yet: email privacy@cubicleapp.com to have yours deleted |

The first time anyone on a team with no automatic tips looks up their tips,
cubicle adds its two starter ones to the team's settings: one about adding
missing details, and one about using a smaller model for routine tasks. This
plugin shows only the first. They hold nothing about you, and your admin can
change them or turn them off in cubicle.

If your admin pauses cubicle for you, Claude stops offering tips and playbooks,
but each lookup still records your plugin version and when you were last
active.

cubicle also counts how many calls you make each hour, to prevent overuse,
and deletes the count within a few days. A failed sign-in is logged like a
tool call.

The tool-call log, the sign-in record and the hourly count are kept as
described above. Every other record in the table is filed under your company
and your entry on its people list. cubicle keeps these records while your company uses cubicle and
deletes them when your company's account is deleted, or when your company asks
us to. To have yours deleted, ask your company's privacy contact, listed in its
privacy notice. If you email privacy@cubicleapp.com instead, we'll pass your
request to your company.

## Signing in

The first time a skill applies, Claude asks you to connect cubicle. Sign in
with your work email. cubicle finds your company from that email, and your
company's privacy notice is shown for you to confirm the first time.

- If your company hasn't added you, cubicle answers: "Your company hasn't
  added you to cubicle yet. Ask your cubicle admin to add you."
- If your email is on more than one company's cubicle list, cubicle
  answers: "Your email is on more than one company's cubicle list, so
  cubicle can't tell which one to use. Ask your cubicle admin to take you
  off the other list."

## Install

In Claude Code, install it from cubicle's marketplace:

```
/plugin install cubicle --marketplace cubicleapp/cubicle-claude-plugin
```

In Claude (chat and Cowork), your company's Claude admin uploads `cubicle-1.3.0.zip` as an organization
plugin. If your company already uploaded `cubicle-1.0.0.zip`, remove it first
and then upload 1.3.0: Claude keeps the connector address from a plugin's
first upload, and 1.1.0 and later connect at a new one. If your company used an
earlier cubicle plugin (built just for your company), remove that too: two
cubicle plugins at once would both show tips.

## License

MIT. See `LICENSE`.
