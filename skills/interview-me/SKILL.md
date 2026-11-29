---
name: interview-me
description: "Interview the user briefly before non-trivial work (a big feature, a design change, a refactor across modules, or a task whose direction is unclear) about the decisions only they can make: at most three questions a round, each with a recommended answer. Use when the user says \"interview me\", \"grill me\", \"先问我\" or \"盲点\". Skip small, reversible, or fully specified tasks."
license: MIT
---

# Interview me

Goal: find the unknowns that would change what gets built, before any work starts.
Facts are your job. Decisions are the user's.

## 1. Decide whether to interview
Skip the interview and just do the task when any of these holds:
- the change is small and can be undone in one step;
- the user already stated the goal, the scope and what "done" means;
- the user has approved the same kind of task before.

If you are unsure, ask once: "要我先问你几个问题再动手吗？"

## 2. Look things up first
Read the code, docs, decision records and history before asking anything.
Never ask the user something you can find out yourself.

## 3. Ask
- Ask only questions whose answer changes the design, the scope, the risk or what
  "done" means. Put the most important first.
- At most 3 questions per round and at most 2 rounds. Stop as soon as nothing
  left would change the plan.
- Each question: one line of context, 2–3 options, and your recommended answer.
  Word it so the user can reply "好" to accept the recommendation.
- Do not ask about small things that are easy to reverse. Decide them yourself and
  list them as assumptions in step 4.
- If the honest answer is "I'll know it when I see it", offer a quick sketch or
  prototype instead of a question.

## 4. Write the brief back
Give a short brief the user can correct in one reply:
- 目标 / 不做什么 / 怎样算完成 (checkable evidence: a test, a screenshot, a number)
- assumptions you made for the user, so they can reject any of them

Start the work only after the user accepts or edits the brief.

## 深问 mode
Only when the user explicitly asks for it (for example "往死里问", "深问", "grill me hard"):
drop the round limits and keep asking, one question at a time with a recommended answer,
until every branch of the plan that matters is resolved or the user says stop.
Never enter this mode on your own.

## Out of scope
Checking that the user understands a finished change before merging is not this skill's
job. The merge card covers that.
