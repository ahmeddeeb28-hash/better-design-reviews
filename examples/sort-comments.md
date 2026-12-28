# Sorting messy comments

A real output from the skill. The people, the ticket and the comments are made up.

**What we asked**

> got these on my booking confirmation screen, help me make sense of them:
>
> - Lead: make it pop
> - PM Sara: where does the cancellation policy go? it's in the ticket BK-14, must be visible before paying
> - Lead: what if the payment fails?
> - Dev Omar: we always use the standard button here, not a custom one
> - Lead: too much text
> - PM Sara: add more detail about the room
> - Omar: what happens on payment error?
> - Lead: I don't love the blue

**What the skill answered**

---

**In short:** your 8 comments come down to 7, because two ask the same thing about payment errors. Start with the cancellation policy and the payment error. The rest is one conflict to settle, one rule to check and two comments too vague to act on yet.

I haven't seen the screen or opened BK-14, and I had no team notes, so this is based only on the comments.

| Original comment | What it means, or what to ask | Source | Next |
|---|---|---|---|
| **Sara:** "where does the cancellation policy go? it's in the ticket BK-14, must be visible before paying" | People need to see the policy before they pay. Check the exact wording in the ticket, and whether this screen comes before or after payment. | Requirement, BK-14, according to Sara, not read yet | Fix, once you've read the ticket |
| **Lead:** "what if the payment fails?"<br>**Omar:** "what happens on payment error?" | Same question twice. What does the person see, were they charged, is the room still held, and how do they try again? | Suggestion, no written rule mentioned | Fix: design the state, or show it if it exists. Ask Omar what the system does with the charge and the room. |
| **Lead:** "too much text"<br>**Sara:** "add more detail about the room" | These pull in different directions. See below. | Suggestion, both | Discuss |
| **Omar:** "we always use the standard button here, not a custom one" | Sounds like a rule. "Is this in the design system? Can you send me the link?" | Source: ask Omar | Ask. If it's written down, use the standard button or explain why this case is different. |
| **Lead:** "make it pop" | Maybe the main button or the key booking details are hard to spot, but that's my guess. "What should people notice first that they don't notice now?" | Suggestion | Ask |
| **Lead:** "I don't love the blue" | Taste, until there's a reason. "Is it hard to read, off brand, or just not your preference?" | Suggestion | Ask once, then park it if it's only preference |

## Needs a conversation

**1. Less text or more room detail?**
- **Less text** protects quick reading: people can check the booking without hunting for the key facts.
- **More detail** protects confidence: people can tell they're booking the right room.

I'd lean towards keeping the few facts people check (room type, dates, guests, total) on the screen and putting the rest behind "Room details". Before you decide, ask Sara which detail is missing and the lead which text feels extra. They may not be talking about the same part. The choice is theirs.

**2. Where does the policy go?**
"Confirmation" can mean the review step before paying or the "you're booked" page after it.
- **If it's before paying:** put the policy near the pay button, so people see it before they tap.
- **If it's after paying:** the policy has to appear on an earlier screen to meet the requirement as Sara describes it. Repeating it here is optional.

Send me the screen and the text of BK-14 and I can check the policy, the button and the amount of text properly. I can also draft short replies to Sara, Omar and your lead, or set up team notes so rules like the button one are written down for next time.
