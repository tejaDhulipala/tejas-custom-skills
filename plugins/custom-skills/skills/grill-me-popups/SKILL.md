---
name: grill-me-popups
description: A relentless interview to sharpen a plan or design, asking every question as a clickable popup.
disable-model-invocation: true
---

> **Ask every question with the AskUserQuestion tool (the clickable popup), never as text in chat.** This overrides the text format shown below; see "Asking with popups" at the end.

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

## Asking with popups

- Ask every round through the `AskUserQuestion` tool. Don't write the questions in chat as text, even when it seems quicker.
- Map the round format onto the popup: question title → `header` (12 characters or fewer), question body → `question`, choices → `options` (2–4, each with a short `description`). Put your recommended answer first, with " (Recommended)" at the end of its label.
- One popup holds at most 4 questions. If the frontier has more, ask them in consecutive popups within the same round, then wait for all the answers before computing the next round.
- The user can always pick "Other" and type their own answer, so open-ended questions still fit: offer the 2–4 most likely answers as options.
- If the `AskUserQuestion` tool isn't available in this session, say so once, then fall back to the text format above.
