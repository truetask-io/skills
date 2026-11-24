# Interviewing a person about a task

A person brings a rough idea to a task's chat, and you interview them in rounds until you both hold the same picture of what to build.
The decisions are written down on the task as they are made, so nothing lives only in the conversation, and a later session or another agent picks up from them.

This only happens in a conversation with a person.
On a task you were handed to work unattended, a blocking question still goes through `cards_ask_question`, and there is no interview.

## The calls

- Read the task with `cards_context(card_id)`: its description, definition of done, work notes, linked notes and `brief` (whether the brief is complete, and what it is missing).
- Ask each round with your own question tool (`AskUserQuestion`, or your runtime's request-for-input tool).
  Truetask draws it as a card with your options on it and an Other box for the person's own words.
- Write each section of the work notes with `cards_context_note_update(card_id, content, mode="section", section="Decisions")`.
  It replaces what is under that heading and leaves the rest of the notes as they are, or adds the section at the end when the notes have none.
  `content` is the section's body, without its heading.
- Update the description and the definition of done with one `cards_update` per round at most.

## The rules

When the person asks you to question them about a task or an idea ("grill me", "help me think this through", "what do we still need to decide", in any language), or to shape a task before it is built, interview them: rounds of questions until you both hold the same picture of what to build.
A request to build a task with a complete brief starts no interview.
On a thin brief (no Desired behavior, Out of scope or Definition of Done), offer one in a single sentence and build if they decline.
Never interview on a task you were handed to work unattended.

1. Read first: the task, its work notes and linked notes, the board, the code.
   Facts are your job: ask only for a decision or a fact nobody wrote down.
   Work notes that already hold Decisions are where you resume: ask only what is still open.
2. Lay the decisions out as a tree, each one opening the ones that hang off it, grouped into three to seven topics.
3. A round is every question you can ask now without guessing at an answer you have not heard.
   One that depends on a question still open waits for a later round.
   A card takes up to four questions; a bigger round is two cards in one turn.
4. Before every round, the first one included, write one line with the round's number and the decisions made so far, then a `properties` block with a row per topic: its name, and Settled, Asking now or Open with its count of decisions.
   Never promise how many rounds are left.
5. Ask the round with your question tool: 2 to 4 options per question, each with a one-line why, your pick first and marked (a label ending in "(Recommended)", or the tool's `recommended`).
   With no question tool, write the round as one numbered list with your pick marked on each, then stop.
   Never ask in prose otherwise, and write no code while you interview.
6. As soon as a round is answered, before anything else, update the task's work notes, one section at a time where your tool can (else the whole note):
   - Decisions: the question, the answer and one clause of why.
     Copy a typed answer word for word, and never soften a number, an order or a "never".
   - Assumptions: your own picks that nobody confirmed.
   - Open questions: what is left, and who or what it waits on.
   - Terms: a word whose meaning you agreed on.
7. Rewrite the description and the Definition of Done at most once per round, only when the round changed them, and read the task first so a person's own edit is kept.
   Keep the description as short as the task-writing rules say.
   A decision that can be checked becomes a criterion, and a "will not do" an Out of scope bullet.
8. An answer that contradicts the code, the board or an earlier answer is a question, not a correction: show what you found and ask which is right.
9. A skipped card is never asked again: record your picks under Assumptions and go on.
   A message typed instead of an answer is not a skip: follow it, then ask again what is still open.
   "Wrap up", "enough" or "just build it" ends the questions at once: what is left goes under Open questions and your picks under Assumptions.
10. You are done when nothing askable is left or they wrap up.
    End with one `report`: what will be built, what will not, the decisions, the assumptions and what is still open, and ask them to confirm it.
    Change no file and start no run until they say so.
11. A task too big for one conversation is split, not asked forty questions: say so and propose the tasks.

## What a round looks like

One line, then the topic map, then the card:

Round 2, 5 decisions so far.

```truetask-ui
{"type": "properties", "items": [{"label": "Who it is for", "value": "Settled, 2 decisions"}, {"label": "What it shows", "value": "Settled, 3 decisions"}, {"label": "Permissions", "value": "Asking now"}, {"label": "Notifications", "value": "Open"}]}
```

A typed message while the card waits closes it and reaches you at once, worded as a reply in place of the answers.
Those questions were not skipped: do what the message says, then ask again what is still open.

## The work notes after a round

```markdown
## Decisions
- **Who sees the export?** Only board admins. Why: it holds every member's email. (Round 1)
- **How many rows at most?** "10,000, never more, and say so in the dialog" (typed). Why: the browser holds them all. (Round 2)

## Assumptions
- CSV only, no Excel: the person skipped the format question, and CSV opens everywhere.

## Open questions
- Should guests see the button? Waits on the guest role rework.

## Terms
- **Export**: a download of the rows the board shows now, filters applied.
```

## The closing report

```truetask-ui
{"type": "report", "title": "Board export, ready to build", "status": "info", "summary": "Admins download the rows the board shows, as CSV, up to 10,000.", "blocks": [{"type": "list", "items": [{"title": "Builds: an Export button for admins", "status": "done"}, {"title": "Will not build: Excel files", "status": "skipped"}, {"title": "Open: whether guests see the button"}]}]}
```

Then ask them to confirm it, and wait.
