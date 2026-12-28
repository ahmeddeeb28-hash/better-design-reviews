# Better design reviews

**Fewer comments. Better reviews.**

A free Claude skill for design reviews. Give it a screen or a pile of messy feedback. It gives you a few clear comments, and each one shows where it comes from and why it matters.

It prepares the review. People still make the decisions.

## The problem

Design reviews go in circles when nobody knows where a comment comes from. A rule, a requirement and a personal opinion all sound the same, so people defend themselves instead of deciding.

## How it works

```mermaid
flowchart LR
    A[Your screen or comments] --> B[First pass]
    N[Your team notes] --> B
    B --> C[Fix what has a clear answer]
    B --> D[Decide together what is still open]
    C --> D
    D --> E[Save the decision and the reason]
    E --> N
```

1. **You share a screen.** Add your team notes if you have them. It works without them too.
2. **It runs a first pass.** It looks at the business, then the customer, then the missing states. It keeps at most seven comments.
3. **You fix the clear ones before the meeting.** Totals that don't add up, missing fees, buttons that don't say what happens.
4. **The team talks only about what's open.** Each choice comes with its options and what each one costs.
5. **You save what was decided, and why.** The next review starts from there.

## Every comment has a source

| Source | Where it comes from | What you do with it |
|---|---|---|
| **Requirement** | The task, spec or brief | Meet it, or question it with the owner |
| **Guideline** | Your team's rules, or a public standard | Follow it, or explain why this case is different |
| **Suggestion** | An idea or an opinion | Challenge it, and keep it only if it helps |
| **Mistake** | Visible on the screen, like a wrong total | Fix it |

## Every comment explains itself

> **Feedback**: The fee is missing from the summary.
> **Why**: People see less money arrive and can't tell why.
> **Business**: A surprise fee costs trust and brings support calls.
> **Suggestion**: Add one line above the total: "Fee: 15 SAR".

If nobody can write the why, it's taste, and the skill says so.

## What you can ask

| Say this | You get |
|---|---|
| "Check this screen before I show it to my lead" | A first pass with what to fix, what to decide and what to keep |
| "Sort these comments for me" | Repeats merged, vague comments turned into questions, conflicts side by side |
| "Prepare my design review" | One page with the open choices only |
| "Save what we decided today" | The decision, the reason and where it applies |
| "Set this up for my product" | Five short questions, then your own team notes |

## See it working

Real outputs from the skill. The screens, people and products are made up.

- [Checking a food order screen](examples/check-a-screen.md)
- [Sorting messy comments](examples/sort-comments.md)

## Install it

**Claude Code.** Run this from the folder you cloned:

```bash
mkdir -p ~/.claude/skills && cp -R better-design-reviews ~/.claude/skills/
```

**Claude app.** Zip the `better-design-reviews` folder and upload it where you manage your skills. Code execution has to be on in Settings. A packed copy is here too: [better-design-reviews.skill](better-design-reviews.skill).

**No install.** Copy the text of [SKILL.md](better-design-reviews/SKILL.md) into any Claude chat and add your screen.

## Make it yours

Say "set this up for my product" and answer five questions:

1. What does the business need people to do?
2. What must always be clear to them?
3. How should it feel, in three words?
4. Which moments are risky?
5. Which comment do you repeat the most, and why?

It writes a `team-notes.md` file. Keep it in your project and the skill will use your rules. The method stays the same for a money app, a delivery app, a clinic or a game. Only the notes change.

## Good to know

- It can be wrong. That's why each comment shows its source, so you can challenge it.
- From one image it can't know what a tap does or whether a state exists somewhere else. It asks instead of guessing.
- It can read Jira, Confluence or Figma only if you connected them to Claude yourself. This part hasn't been tested yet.
- It doesn't post comments or change your designs unless you ask.

## What's inside

```
better-design-reviews/SKILL.md   the skill, in plain text
better-design-reviews.skill      the same skill, packed
examples/                        real outputs on made-up cases
page/index.html                  a simple page for sharing the skill
```

Made by Ahmed Deeb, [@deeblab](https://x.com/deeblab)
