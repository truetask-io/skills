# The truetask-ui catalog

One fenced block whose info string is `truetask-ui` holds one JSON object.
The object's `type` names a component and the rest of its keys carry that component's data.
Containers (`report`, `section`, `tabs`, `accordion`, `columns`) hold other blocks in `blocks`.

A field marked `md` takes Markdown, including Truetask's own links.
A field marked `short` is one line and is clipped at 300 characters.
`*` marks a field the type cannot do without.

## What gets dropped

The app validates every block before it draws anything, because an agent's output can carry text from a tool result it did not write.

- An unknown `type` means the whole block is shown as its source.
- An unknown field name is dropped without a word. A field whose value fails its check is dropped too, and if it was required the whole component goes.
- Over a cap, the extra items are cut (the first 100 table rows, the first 8 stats) and the rest still draws.
- Raw HTML, scripts and style never render. There is no field for them.
- A picture only ever comes from a file in the workspace, named by its id in an `image` block. No outside address loads.
- A link survives only as one of Truetask's own chip links, `http(s)` or `mailto`.

So an example that validates today can stop validating when the catalog changes.
Never invent a field because it would read well: if the catalog has no place for something, say it in a `text` block or a `summary`.

## Caps

| What | Cap |
| --- | --- |
| One block's JSON | 40,000 bytes |
| Components in one block | 200 |
| Containers inside containers | 5 deep |
| A Markdown field | 4,000 characters |
| A label, title or cell | 300 characters |
| List, files, properties items | 50 |
| Table | 8 columns, 100 rows |
| Chart | 120 rows, 6 series, a pie 8 slices |
| Steps | 30 |
| Progress bars | 10 |
| Stats tiles | 8 |
| Tabs | 6 |
| Accordion panels | 20 |
| Columns | 2 or 3 |
| Actions | 4, at most one `primary` |
| Badges, people, tasks | 20 |
| Watches | 10 |
| Code | 4,000 characters |

## Status words

`list` and `steps` items take `done`, `active`, `pending`, `skipped`, `blocked` or `failed`.
A `report` takes `done`, `partial`, `blocked`, `failed` or `info`.
A `callout` takes a `tone`: `info`, `success`, `warning` or `danger`.
A `stats` item takes a `tone` of `good`, `bad` or `neutral`, and a `trend` of `up`, `down` or `flat`.
`files` items take a `change` of `added`, `modified`, `deleted` or `renamed`.

## report

`{title*, status, summary: md, blocks: [...]}`

The shape for a finished piece of work, and for any answer to "where does this stand".
Put everything else inside it rather than writing several blocks in a row.

```truetask-ui
{"type": "report", "title": "Importer handles the 1904 date system", "status": "partial", "summary": "Dates from Mac-era workbooks land on the right day now. The timezone case is still open, so I left it out of scope and filed what I know.", "blocks": [{"type": "callout", "tone": "warning", "title": "Still open", "text": "A workbook saved in UTC+13 shifts one day forward. Reproducing it needs a file from that machine."}, {"type": "files", "items": [{"path": "api/v1/_shared/sheet_dates.py", "change": "added", "added": 64, "note": "epoch detection"}, {"path": "api/v1/import_rows.py", "change": "modified", "added": 9, "removed": 4}]}, {"type": "steps", "items": [{"title": "Reproduced with the customer's workbook", "status": "done", "time": "12m"}, {"title": "Fix plus unit tests", "status": "done", "text": "`test_sheet_dates.py`, 14 cases"}, {"title": "Timezone case", "status": "blocked", "text": "Needs a file saved in UTC+13."}]}]}
```

## stats

`{items*: [{label*, value*, hint, trend, tone}]}`

Up to 8 headline numbers.
A value can be a number or a short string.
Never use stats for a series over time: that is a chart.

```truetask-ui
{"type": "stats", "items": [{"label": "Open tasks", "value": 34, "hint": "7 overdue", "tone": "bad"}, {"label": "Done this week", "value": 12, "trend": "up", "tone": "good"}, {"label": "Median age", "value": "6 days", "trend": "flat"}]}
```

## table

`{columns*, rows*, caption}`

Rows that share the same fields.
A column is a string, or `{"label": "Count", "align": "right"}`.
A row is a list of cells in column order, or an object keyed by the column labels.
A column whose cells are all numeric is right-aligned for you.

```truetask-ui
{"type": "table", "caption": "Slowest endpoints, last 24h", "columns": ["Endpoint", {"label": "Calls", "align": "right"}, {"label": "p95", "align": "right"}], "rows": [["GET /v1/cards", "18420", "310 ms"], ["POST /v1/search", "2110", "1.4 s"], ["GET /v1/boards", "9040", "90 ms"]]}
```

## list

`{items*: [{title*: md, text: md, status, meta}], numbered}`

Findings, checks, options: things that each have a state.
An item can be a bare string when it carries nothing but a title.

```truetask-ui
{"type": "list", "items": [{"title": "Token is logged on refresh", "text": "`auth.js:142` writes the bearer into the console on every refresh.", "status": "failed", "meta": "security"}, {"title": "Rate limit missing on the public form", "status": "active", "meta": "api"}, {"title": "Password reset mail renders in dark mode", "status": "done"}]}
```

## files

`{items*: [{path*, change, added, removed, note}]}`

The files you touched, with line counts.
Use it in a report instead of pasting a diff.
Write each path relative to the repository's root: in a task's chat, the person opens a row to read that file's diff, which Truetask reads from git on the computer you work on.

```truetask-ui
{"type": "files", "items": [{"path": "svelte/src/lib/components/agent-ui/spec.js", "change": "modified", "added": 18, "removed": 2, "note": "chart series cap"}, {"path": "svelte/src/lib/components/agent-ui/spec.spec.js", "change": "modified", "added": 24}, {"path": "docs/old-ui-notes.md", "change": "deleted", "removed": 61}]}
```

## steps

`{items*: [{title*, status, text: md, time}]}`

What happened, in order.
Up to 30.
`time` is a short label you write yourself, not a timestamp the app formats.

```truetask-ui
{"type": "steps", "items": [{"title": "Read the task and its linked notes", "status": "done", "time": "2m"}, {"title": "Reproduced the bug end to end", "status": "done", "text": "Fresh browser profile, five languages.", "time": "15m"}, {"title": "Fix", "status": "done", "time": "40m"}, {"title": "Browser pass in light and dark", "status": "skipped", "text": "No display on this runner."}]}
```

## progress

`{items*: [{label*, value*, max, hint}]}`

Up to 10 bars.
`max` defaults to 100, so a percentage needs no `max`.

```truetask-ui
{"type": "progress", "items": [{"label": "Locales translated", "value": 3, "max": 5, "hint": "de and pt left"}, {"label": "Checklist", "value": 9, "max": 13}]}
```

## properties

`{items*: [{label*, value*: md}]}`

Facts as label and value, up to 50.
The right shape for settings, an environment, a decision record.

```truetask-ui
{"type": "properties", "items": [{"label": "Branch", "value": "`PROJ-412-importer-dates`"}, {"label": "Stack", "value": "worktree stack on port 5241"}, {"label": "Reviewer", "value": "[Ada Lovelace](#/tt-user/u7k2m9x4qp1wz3t)"}]}
```

## callout

`{tone, title, text: md}`

The one thing the reader must not miss.
One per answer: a second callout makes the first one ordinary.

```truetask-ui
{"type": "callout", "tone": "danger", "title": "Do not deploy yet", "text": "The migration drops `cards.legacy_key` and the importer still reads it. Land the importer change first."}
```

## chart

`{kind*, data*, x, series, stacked, unit, title}`

`kind` is `bar`, `line`, `area` or `pie`.
`x` names the label key, default `label`.
Name `series` when you want your own labels or a fixed order; otherwise every numeric key of the first row becomes one.
120 rows, 6 series, and a pie keeps 8 slices.

```truetask-ui
{"type": "chart", "kind": "line", "title": "Open tasks per week", "x": "week", "series": [{"key": "open", "label": "Open"}, {"key": "done", "label": "Done"}], "data": [{"week": "W36", "open": 31, "done": 8}, {"week": "W37", "open": 34, "done": 11}, {"week": "W38", "open": 29, "done": 14}, {"week": "W39", "open": 22, "done": 19}]}
```

```truetask-ui
{"type": "chart", "kind": "bar", "title": "Tasks per list", "unit": "tasks", "data": [{"label": "Ideas", "count": 12}, {"label": "Todo", "count": 7}, {"label": "In Progress", "count": 3}, {"label": "Review", "count": 2}]}
```

## text

`{text*: md}`

A paragraph inside a container, when the thing you have to say is prose.
Outside a container, write the sentence as plain text before the block instead.

```truetask-ui
{"type": "section", "title": "Why the first fix did not hold", "blocks": [{"type": "text", "text": "The listener ran before the board's lists arrived, so the card landed in the first list it could find. Waiting for the lists is the fix; the earlier guard only made the race rarer."}]}
```

## section

`{title, blocks*}`

A titled group inside a report.
It needs blocks: an empty section is dropped.

```truetask-ui
{"type": "report", "title": "Release 1.3.106 checks", "status": "done", "blocks": [{"type": "section", "title": "Backend", "blocks": [{"type": "list", "items": [{"title": "Suite", "text": "412 passed", "status": "done"}, {"title": "Release images start", "status": "done"}]}]}, {"type": "section", "title": "Frontend", "blocks": [{"type": "list", "items": [{"title": "vitest", "text": "2,322 tests", "status": "done"}, {"title": "lint", "text": "0 errors", "status": "done"}]}]}]}
```

## tabs, accordion, columns

`tabs {tabs*: [{label*, blocks*}]}` up to 6.
`accordion {items*: [{title*, blocks*, open}]}` up to 20.
`columns {columns*: [{title, blocks*}]}`, 2 or 3, and a column's title is optional.

Use them when a reader needs one part at a time.
Do not wrap a single list in a tab.

```truetask-ui
{"type": "tabs", "tabs": [{"label": "Chrome", "blocks": [{"type": "list", "items": [{"title": "Light", "status": "done"}, {"title": "Dark", "status": "done"}]}]}, {"label": "Safari", "blocks": [{"type": "list", "items": [{"title": "Light", "status": "done"}, {"title": "Dark", "status": "failed", "text": "Selection colour is unreadable on the inset token."}]}]}]}
```

```truetask-ui
{"type": "accordion", "items": [{"title": "What I changed", "open": true, "blocks": [{"type": "files", "items": [{"path": "api/v1/webhooks.py", "change": "modified", "added": 31, "removed": 6}]}]}, {"title": "Why the retry is 5 minutes", "blocks": [{"type": "text", "text": "Three customers' endpoints answer in under a minute after a deploy. A shorter retry doubled the duplicate deliveries without catching more of them."}]}]}
```

```truetask-ui
{"type": "columns", "columns": [{"title": "Before", "blocks": [{"type": "properties", "items": [{"label": "Cold start", "value": "2.4 s"}, {"label": "Bundle", "value": "1.1 MB"}]}]}, {"title": "After", "blocks": [{"type": "properties", "items": [{"label": "Cold start", "value": "0.9 s"}, {"label": "Bundle", "value": "740 kB"}]}]}]}
```

## badges

`{items*: [{label*, tone}]}`

Short labels side by side: a state, a count, a category.
`tone` is `neutral` (the default), `info`, `success`, `warning` or `danger`.
A bare string is a label.

```truetask-ui
{"type": "badges", "items": [{"label": "Ready", "tone": "success"}, {"label": "2 blocked", "tone": "warning"}, {"label": "Backend"}]}
```

## card

`{title*, description: md, blocks}`

A titled group with a line of description, holding other blocks like a `section`.

```truetask-ui
{"type": "card", "title": "Release 1.3.106", "description": "What ships this week, and who carries it.", "blocks": [{"type": "text", "text": "Three tasks are in review."}, {"type": "separator"}, {"type": "empty", "title": "No overdue tasks", "text": "Nothing is late this week."}]}
```

`separator` (`{}`) draws a thin rule between blocks.
`empty` (`{title, text: md}`, one of them) says plainly that there is nothing to show.

## people

`{items*: [{user*, name, meta}]}`

People in the workspace, with their pictures.
`user` is the person's id: the app draws their own name and picture, and `name` shows only for someone the reader cannot see.
`meta` is a short role or note.

```truetask-ui
{"type": "people", "items": [{"user": "k3m9x2p7q1w5r8t", "name": "Ada Lovelace", "meta": "Owner"}]}
```

## tasks

`{items*: [{task*, note}]}`

Tasks as rows that open the task.
`task` is the task's key (`DEVE-42`) or id, and nothing else: the app draws the live title and state, so never write a title here.
A task the reader cannot see draws as a quiet unavailable row.
In the Truetask AI window the tasks an answer lists in a `tasks` block, or links, become the conversation's working set (what "them" means in the person's next message) when one of them is new to it.
So list the group an answer is about, the tasks you looked up or acted on, in a `tasks` block.

```truetask-ui
{"type": "tasks", "items": [{"task": "DEVE-42", "note": "Lands once the review is in."}]}
```

## code

`{text*, language, title, numbered, start, highlight, tone}`

A command, a log excerpt, a diff or a reply body, kept line by line, with a copy button.
Whenever you ask the person to copy or paste something, this is where it goes: one block per thing to paste, never the text inline in a sentence.
`language` is a short name such as `bash`, `json`, `ts` or `python`, and the app colours the code for it.
`diff` colours each line that starts with `+` or `-` as added or removed.
`title` names what the code is: the file it comes from, or `Terminal` for output.
`numbered: true` numbers the lines, and `start` numbers them from that line, for an excerpt from the middle of a file.
`highlight` lists the line numbers to call out, counted the way the block numbers them.
`tone: "danger"` draws an error or the output of a run that failed.

```truetask-ui
{"type": "code", "language": "bash", "text": "scripts/worktree-stack.sh up"}
```

```truetask-ui
{"type": "code", "title": "svelte/src/lib/js/api.js", "language": "js", "start": 41, "highlight": [42], "text": "const res = await fetch(url, opts);\nif (res.status === 503) return retry();"}
```

```truetask-ui
{"type": "code", "title": "pnpm run lint", "tone": "danger", "text": "src/app.js\n  12:5  error  'x' is defined but never used  no-unused-vars"}
```

## sources

`{title, items*: [{url*, title}]}`

The web pages an answer used, as one line that counts them and opens on a link per page.
`url` is an `http` or `https` address; `title` is the page's own title, and the row shows its host without one.
Use it after research, so the person can check what the answer stands on.

```truetask-ui
{"type": "sources", "items": [{"title": "Dependency Pre-Bundling", "url": "https://vite.dev/guide/dep-pre-bundling"}, {"url": "https://pnpm.io/cli/store"}]}
```

## tests

`{title, duration, items*: [{name*, tests: [{name*, status*, error}], passed, failed, skipped, duration}]}`

A test run, one item per suite or test file, counted as passed, failed and skipped.
`status` is `passed`, `failed` or `skipped`; a failed test carries its `error`, the assertion or the stack as the run printed it.
List the tests of a suite that failed, and give a clean suite as its counts alone.
What failed opens by itself, so the person lands on it.

```truetask-ui
{"type": "tests", "title": "Unit tests", "duration": "4.2s", "items": [{"name": "cache.spec.js", "tests": [{"name": "keys the lockfile", "status": "passed"}, {"name": "keys the config", "status": "failed", "error": "Expected: 2\nReceived: 3"}]}, {"name": "api.spec.js", "passed": 18}]}
```

## image

`{file*, alt}`

A picture from a file in the workspace, by the file's id.
Nothing else loads: no outside address, no data URL.

```truetask-ui
{"type": "image", "file": "f7h2j9k4m1n6p3q", "alt": "The board after the move"}
```

## actions

`{items*: [{label*, reply | href | copy, primary}]}`

The next moves, as buttons.
At most 4, at most one `primary`.
Under an answer in a conversation, one or two, and only when a follow-up clearly fits the result in it; most answers end without any.

- `reply` sends those words as the person's next message. A bare label does this with the label itself.
- `href` takes a Truetask chip link (`#/tt-card/...`, `#/tt-note/...`, `#/tt-board/...`) or a web page.
- `copy` puts text on their clipboard.

```truetask-ui
{"type": "actions", "items": [{"label": "Land it", "reply": "Land the change on main", "primary": true}, {"label": "Open the task", "href": "#/tt-card/c4n8v2b6m1q9r5s/b3x7h1k5p9t2w6y"}, {"label": "Copy the install command", "copy": "npx skills add truetask-io/skills"}]}
```

One link asks for a folder on the person's computer, in place of paths you guessed for them to choose from: `"href": "#/tt-folder"`.
It works when you run on that computer through Truetask Helper, in a chat with the person: the button opens a folder picker there, and the folder they take arrives as their next message, as its full path.
So ask in one sentence, put the button last and end your turn there.
Anywhere else (Truetask AI, an agent connected only through the API or MCP, a comment, a task run nobody is watching) the button is not drawn, so do not ask this way there.

```truetask-ui
{"type": "actions", "items": [{"label": "Choose the folder", "href": "#/tt-folder", "primary": true}]}
```

## pick

`{prompt*}`

Asks which tasks, without making the person type their names.
In the Truetask AI window they point instead: they drop tasks on the chat, or tap the ones selected or open on their screen.
Those tasks arrive attached to their next message, so put the block last and end your turn there.
Anywhere tasks cannot be pointed at, the block reads as its question.

```truetask-ui
{"type": "pick", "prompt": "Which tasks is this report for?"}
```

## keep

`{text*, cue, kind: rule|brief, name}` or `{goal*}`

Offers to keep how the person wants work run, so every agent working for them follows it later.
Offer one when they state a standing rule ("always", "from now on"), correct how you ran something, or Truetask marks their message as a repeated request.
`text` is the rule in one sentence, in their words and language, and `cue` is 3 to 6 words a later request about it will contain.
A request they repeat is a brief: add `"kind": "brief"` and a `name` of 2 to 4 words, and make `text` the request without what changes each time.
Only their tap keeps it, so put it last and offer one per answer.
Never offer one on a task you were handed to work, for a one-off, or for a note you were already given.

```truetask-ui
{"type": "keep", "text": "UI tasks go to Fable, the rest to Opus.", "cue": "ui task model agent"}
```

`{goal*}` instead of `text` offers to save a goal the person said: something they, or the business, want to reach in the coming weeks or months, that is not saved yet.
`goal` is one line of at most 140 characters, in their words and language.
Their tap saves it as their own goal, private to them and their agents, or, for an owner or an admin, as one of the workspace's.
Never save a goal yourself and never say it is saved.

```truetask-ui
{"type": "keep", "goal": "Land three hospital projects by the end of next year"}
```

## profile

`{fields*: [name|kind|industry|team_size|stage|goals|tools|hours], guess: {field: value}, text}`

Asks the person for facts the workspace profile does not hold yet, and their tap saves them.
Use it only when they asked to fill the profile in, or Truetask handed you an ask with the block to end on, and put it last.
`guess` holds your best guess for a field only where what you know of the workspace supports one; leave out a field you would be inventing.
Never write those fields yourself after asking, and never ask about them in prose.

```truetask-ui
{"type": "profile", "fields": ["industry", "team_size"], "guess": {"industry": "Architecture", "team_size": "2-10"}, "text": "Two facts would make my help fit this studio."}
```

## watches

`{items*: [{watch*, name}]}`

The person's watches, each as a card: what it reads, when it is checked, what the last check found and when the next one is, with buttons to edit and delete it.
`watch` is the watch's id, from `watches_create` or `watches_list`, and nothing else: the app draws the rest from the record, live.
`name` shows only where the reader cannot see that watch, since a watch is one person's own.
End an answer that made, changed or listed watches with one, and keep your words to a sentence or two: never list watches as prose or a table, and never repeat what the card shows.

```truetask-ui
{"type": "watches", "items": [{"watch": "6v9z5s0jihy4z8r", "name": "Electric vehicles"}]}
```

## Links inside a block

Any `md` field takes Truetask's own links, and they open in place:

- a task: `[Title](#/tt-card/<card_id>/<board_id>)`
- a board: `[Name](#/tt-board/<board_id>)`
- a person: `[Name](#/tt-user/<user_id>)`
- a note: `[Title](#/tt-note/<note_id>/<board_id>)`
- a form: `[Title](#/tt-form/<form_slug>)`

Never show a raw 15-character id as visible text.
An id belongs in the href; the link text is the name.
