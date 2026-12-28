# Checking a food order screen

A real output from the skill. The screen is made up, with mistakes planted on purpose.

<img src="order-screen.png" width="280" alt="A made-up food order screen. It says arriving 7:10 PM while the current time is 7:42 PM, and has a red Submit button.">

**What we asked**

> review this order screen pls. our team notes: goal = order arrives as promised. always clear = when it arrives. feel = honest, quick, friendly. writing style = buttons say what happens next. colors: red is only for errors

**What the skill answered**

---

**In short:** Not ready yet. The screen promises 7:10 PM when it's already 7:42 PM, so it fails on the one thing your notes say must always be clear. The total is also wrong by $2.00.

**Assumed:** the person has already paid and is checking where their food is. The goal comes from your team notes.

## Fix before the meeting

**1. The arrival time has already passed** · Mistake, visible on the screen. Also a guideline, team notes: "always clear = when it arrives"
> **Feedback**: It says "Arriving 7:10 PM", and the line below says it's 7:42 PM. The headline still cheers "Your order is on the way!", and the only hint of a delay is "Delays may occur due to operational circumstances". If the times are placeholders, the late version still needs designing.
> **Why**: The person can't tell when the food will come, or whether anyone knows it's late.
> **Business**: Your goal is that the order arrives as promised. Once that slips, an honest new time is what keeps trust. Without one, people are likely to contact support.
> **Suggestion**: When it's late, change the headline to "Your order is running late". Below it: "New arrival time: 7:55 PM" (example, use the live estimate) and "Sorry, we said 7:10 PM." Remove the current time and the "operational circumstances" line.

**2. The total doesn't add up** · Mistake, visible on the screen
> **Feedback**: $18.00 + $4.50 + $3.00 is $25.50, but the total says $27.50.
> **Why**: The person sees $2.00 they can't explain and wonders if they were overcharged.
> **Business**: An unexplained charge costs trust and can lead to refund requests. It also goes against "honest" in your notes.
> **Suggestion**: If a fee or tip is missing, add its line above the total, with its real name and "$2.00". If not, correct the total to "$25.50".

**3. The main button is red** · Guideline, team notes: "red is only for errors"
> **Feedback**: The biggest colored element on the screen is a solid red button, and nothing about it is an error.
> **Why**: It reads as a warning, so people may hesitate or think something failed.
> **Business**: If red is used for normal actions, it stops working when something really goes wrong.
> **Suggestion**: Use your normal main button color. Keep red for a real problem, such as a failed payment.

**4. The delay note and "Contact" are too pale** · Guideline, WCAG text contrast (1.4.3). Measure the exact values in the design file
> **Feedback**: Both are small, light grey text on white, and hard to read.
> **Why**: These are the two things a person with a late order looks for, often outdoors or in a hurry.
> **Business**: People who miss the update or can't find help get more frustrated with an order that is already late.
> **Suggestion**: Use the same dark text color as the order items for both. Rename "Contact" to say what happens next, for example "Chat with support" if it opens a chat.

## Decide together

**What is the main button for?** "Submit" breaks your writing rule, "buttons say what happens next", and the order is already placed, so there is nothing left to submit. The new words depend on the job you give it:

- **Get help**, "Get help with this order": useful when the order is late, but may bring more support contacts.
- **Contact the courier**, "Call the courier": quick, but interrupts someone who is driving.
- **No main button**: keeps the focus on the arrival time, but help is easier to miss.

I'd lean to no main button while the order is on time, and "Get help with this order" once it's late.

## Couldn't check

- Is there a design for when no new time is known yet, or when the order is canceled or delivered?
- The map is a placeholder. Will it show the courier, and what appears if the location isn't available?
- Can people see the delivery address anywhere? It isn't on this screen.

## Keep

- The arrival time is bold and sits above the order items. That's the right place for it once the time is correct.
- The items, delivery and total are in one simple list. That made the $2.00 gap easy to spot, so keep every charge on its own line.
