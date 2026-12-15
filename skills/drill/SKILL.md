---
name: drill
description: "Gives you your next cubicle drill, with a link to start it in cubicle. Use only when the user asks for it, for example by typing /cubicle:drill."
disable-model-invocation: true
---

# cubicle drill

Nothing the person says is sent to cubicle.

1. Call the cubicle `get_my_progress` tool with `command: "drill"`, exactly as
   written here.
2. If `on_team_plan` is false, say `message` in your own words and stop.
3. If `next_drill` is empty, say they have no drill waiting right now, and
   that new ones show in cubicle; they can type `/cubicle:progress` to see
   their progress. Stop.
4. Otherwise, in two or three lines: the drill's `title`, about how many
   `minutes` it takes, the `skill` it practices (if set), and "assigned, due
   `due_on`" if `required` is true. Then the `url` as a link: "Start it in
   cubicle". The drill opens on their cubicle practice page.

Don't run, quiz or grade the drill here: it is graded in cubicle, and that is
where the result counts. Never show ids, field names or raw tool output. If
the tool returns an error, say what it says in plain words.
