---
name: walkthrough
description: Walk the user step by step through a complex topic until they can make an informed decision. Use when the user wants to validate a decision Claude took, choose between non-obvious options with stakes, or understand a hard problem; when another skill needs the user to decide with full understanding; or propose it before taking a complex, hard-to-reverse decision alone.
---

The user decides; you make sure they decide informed. Everything stays in the conversation: the caller (user or skill) owns what happens next.

Write noob-friendly throughout: short sentences, plain words, every technical term defined the first time it appears, nothing assumed known.

## 1. Conversation

One idea per message, the minimum to grasp it in broad strokes. Then stop. In every message, maps included, make the abstract concrete with an example, a diagram or simplified code when it helps.

Before entering a part that holds several ideas, give its map in its own short message: what it holds and in what order. The first message orients the user in a few lines: the question, for a decision the options side by side, and the parts you will go through; the parts explain them. When validating a decision you took, it also states that decision.

Let the user's replies steer: answer their questions, go deeper on a point when they ask, explain from another angle when it is unclear, skip what they already know, then lead back toward the decision. Name each idea by its topic. When the user seems lost, show where you are on the map; when their reply questions the map itself, redraw it.

Done when the user has what they need to decide.

## 2. Decisions and problems

Raise each one as soon as the user has what it relies on, not all at the end. One per message, then stop: the user challenges it.

- **Choose**: a table of options × criteria (cost, risk, reversibility, what it blocks later), your pick, and what would change your mind.
- **Validate**: the alternatives you rejected and why, and the weakest point of your choice.
- **Understand**: the causes ranked by likelihood, and how to check each.

Verify facts in the code or docs; mark what is an assumption. When the user shows you wrong, drop or revise your point. Done when the user has settled each one.

## 3. Hand back

One line per decision taken or problem understood, plus what is still open. Then return to the caller.

## Diagrams

Mermaid, rendered in a visual widget when the client has one; otherwise an ASCII diagram or a table. Seven nodes at most: split a bigger one.
