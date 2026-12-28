![Fewer comments. Better reviews. Six tangled cables pass through a comb and come out as four straight ones, tagged The ticket, The guideline, Team decision and No source yet. The last one is not plugged in.](images/cover.gif)

# Better design reviews

Give it a screen or a pile of messy feedback. It gives you a few clear comments, and each one shows where it comes from and why it matters. It prepares the review. People still make the decisions.

[How it works](#how-it-works) · [Install it](#install-it) · [Your first review](#your-first-review) · [Ideas to try](#ideas-to-try)

## The problem

Design reviews go in circles when nobody knows where a comment comes from. A rule, a requirement and a personal opinion all sound the same, so people defend themselves instead of deciding.

## How it works

![Five steps. Share a screen, get a first pass, fix the clear ones, decide together, save the reason. What you save becomes your team notes.](images/how.png)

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

![A money transfer screen with one comment. Feedback: the fee is missing from the summary. Why: people see less money arrive and can't tell why. Business: a surprise fee costs trust and brings support calls. Suggestion: add one line above the total, Fee: 15 SAR.](images/comment.png)

If nobody can write the why, it's taste, and the skill says so.

## Install it

**Claude Code.** Run this from the folder you cloned:

```bash
mkdir -p ~/.claude/skills && cp -R better-design-reviews ~/.claude/skills/
```

**Claude app.** Zip the `better-design-reviews` folder and upload it where you manage your skills. Code execution has to be on in Settings. A packed copy is here too: [better-design-reviews.skill](better-design-reviews.skill).

**No install.** Copy the text of [SKILL.md](better-design-reviews/SKILL.md) into any Claude chat and add your screen.

## Your first review

1. **Pick one screen.** A screenshot is enough. One screen gets a better review than ten.
2. **Say who it's for and what it must do.** One sentence. This is what turns opinions into reasons.
3. **Add what you have.** The task, the spec or your team notes. Without them, most comments will be suggestions.
4. **Fix the clear ones first.** Then send the open choices to your team before the meeting.
5. **Push back.** If a comment is wrong, say why. A good reason is worth saving.

The more you say, the better it gets:

| Instead of | Try |
|---|---|
| "Review this" | "Review this checkout for people who buy for the first time. They must see the delivery fee." |
| "Is this good?" | "What could stop someone from finishing this?" |
| "Give me feedback" | "I can only fix three things today. Which ones?" |

## What you can ask

| Say this | You get |
|---|---|
| "Check this screen before I show it to my lead" | A first pass with what to fix, what to decide and what to keep |
| "Sort these comments for me" | Repeats merged, vague comments turned into questions, conflicts side by side |
| "Prepare my design review" | One page with the open choices only |
| "Save what we decided today" | The decision, the reason and where it applies |
| "Set this up for my product" | Five short questions, then your own team notes |

## See it working

![A food order screen before and after the review. Before: it promises 7:10 PM when it is already 7:42 PM, the total is wrong, the main button is a red Submit, and the help link is too pale. After: it says the order is late, gives a new time, corrects the total and offers help.](images/before-after.png)

The before screen has mistakes planted on purpose. The skill doesn't draw screens. We made the after screen separately, following its comments.

Real outputs from the skill. The screens, people and products are made up.

- [Checking a food order screen](examples/check-a-screen.md)
- [Sorting messy comments](examples/sort-comments.md)

## Make it yours

Say "set this up for my product" and answer five questions:

1. What does the business need people to do?
2. What must always be clear to them?
3. How should it feel, in three words?
4. Which moments are risky?
5. Which comment do you repeat the most, and why?

It writes a `team-notes.md` file. Keep it in your project and the skill will use your rules. The method stays the same for a money app, a delivery app, a clinic or a game. Only the notes change.

Don't want to start from an empty page? Copy one of the [starter notes](starter-notes.md) for a money app, a delivery app, a clinic or a game.

## Ideas to try

- **Review something you already shipped.** Nobody is defending it anymore, so it's a safe place to start.
- **Ask where it comes from.** Take five comments from your last review and guess the source of each one. Then let the skill sort them and compare.
- **Check your own comments before you send them.** Leads can use it too. If you can't fill in the why, wait.
- **Write down ten comments you repeat.** Add the reason for each, and you have your first team notes.
- **Give the notes to a new designer.** They can see what the team decided, and why, on their first day.
- **Look only for missing states.** Ask "what happens here when it's late, empty, failed or canceled?"
- **Close every review with one line.** What did we decide, and why? Save it before people leave.

## Good to know

- It can be wrong. That's why each comment shows its source, so you can challenge it.
- From one image it can't know what a tap does or whether a state exists somewhere else. It asks instead of guessing.
- It can read Jira, Confluence or Figma only if you connected them to Claude yourself. This part hasn't been tested yet.
- It doesn't post comments or change your designs unless you ask.

## What's inside

```
better-design-reviews/SKILL.md   the skill, in plain text
better-design-reviews.skill      the same skill, packed
starter-notes.md                 team notes to copy and change
examples/                        real outputs on made-up cases
images/                          the pictures on this page
page/index.html                  a simple page for sharing the skill
```

## What's new in 1.1

- Ask for two things at once, like "sort these comments and check the screen", and you get one answer without repeats.
- If a comment goes against a requirement, the skill says which one, and who could change it.
- Before you save a decision, it checks it against the task too.

Made by Ahmed Deeb, [@deeblab](https://x.com/deeblab)
