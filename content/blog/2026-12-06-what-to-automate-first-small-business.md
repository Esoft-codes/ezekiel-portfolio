---
title: What to automate first in a small business, a scoring method
date: 2026-12-06
description: Not sure what to automate first in a small business? Score each task on five questions, do the maths, and start with the one that pays back fastest.
tags: Automation, Business
---

If you are deciding what to automate first in a small business, start with the task that happens most often, follows the same rules every time, and makes a customer wait when nobody gets to it. For most businesses that is the first reply to a new enquiry or booking request, not the accounts or the "big AI project". Below is the simple scoring method I use with owners, so you can pick your first automation in about 30 minutes instead of guessing.

## Why picking the wrong first automation costs you

Most owners start with whatever annoys them most this week, or whatever they saw in a video. That often turns out to be a task that happens twice a month, or one that needs judgement every time. The automation gets built, it saves very little, and the owner decides "automation doesn't work for us".

Your first automation has one job: save real time quickly, so you trust the process and fund the next one. That means boring, frequent and predictable beats clever.

## How to list the tasks worth considering

Before you score anything, write down every repeated task for one normal week. Ask yourself and your staff:

1. What do we copy from one place to another? (Form to spreadsheet, WhatsApp to CRM, email to invoice.)
2. What do we send the same message for? (Confirmations, reminders, price lists, directions.)
3. What do customers wait on us for? (Replies, quotes, booking confirmations.)
4. What do we forget to do? (Follow ups, review requests, chasing unpaid invoices.)
5. What do we check by hand? (Is this slot free, did they pay, is this lead new.)

Aim for 10 to 20 tasks. Write each one as a verb and an object: "reply to Instagram DM enquiries", "confirm tomorrow's bookings", "add Facebook leads to the sheet".

## How to decide what to automate first in a small business

Score each task from 1 (low) to 3 (high) on these five questions. Add them up. The highest total is your first automation.

| Question | 1 point | 2 points | 3 points |
| --- | --- | --- | --- |
| How often does it happen? | A few times a month | A few times a week | Daily or many times a day |
| How long does it take each time? | Under 2 minutes | 2 to 10 minutes | Over 10 minutes |
| Are the rules the same every time? | Needs judgement each time | Mostly the same, some exceptions | Always the same steps |
| Is the information already digital? | On paper or in someone's head | Spread across apps | In a form, sheet, CRM or inbox |
| Does a customer wait when it is late? | No one notices | Staff wait | A customer or lead waits |

Two notes on this:

- **The rules question matters most.** A task that scores 3 on rules is a plain automation (n8n, Make.com or Zapier). A task that scores 1 on rules may still be automatable, but it needs AI and more testing, so it should not be your first.
- **The "customer waits" question is your money question.** A lead who waits hours for a reply may book someone else. Speed on the first reply is usually where automation pays for itself first.

## A worked example with the maths

Here is an example for a small clinic or salon that takes bookings by phone and WhatsApp. These numbers are made up to show the method, so use your own.

| Task | Times per week | Minutes each | Minutes per week | Score (out of 15) |
| --- | --- | --- | --- | --- |
| Reply to new WhatsApp enquiries with prices and booking link | 60 | 3 | 180 | 14 |
| Send reminders for tomorrow's appointments | 40 | 2 | 80 | 14 |
| Copy Facebook ad leads into a spreadsheet and call them | 20 | 6 | 120 | 12 |
| Chase unpaid invoices | 5 | 10 | 50 | 10 |
| Write the monthly social media plan | 1 | 120 | 120 | 6 |

The monthly social plan takes as much time as the leads task, but it scores low because it happens once, needs judgement, and nobody is waiting on it. The WhatsApp reply wins: it happens all day, it is mostly the same answer, and a lead is waiting.

To turn minutes into a rough monthly figure, multiply minutes per week by 4 and divide by 60. In this example, the WhatsApp reply task is 180 × 4 ÷ 60 = 12 hours a month. That is an estimate, and it ignores the bookings you win back by replying faster, which is usually the bigger gain.

## Should you use plain automation, AI, or a person?

Once you know the task, decide what kind of build it needs. This decision table keeps things honest:

| If the task... | Use | Example |
| --- | --- | --- |
| Follows fixed steps with fixed data | Plain automation (no AI) | New form lead goes into the CRM and gets a welcome message |
| Needs to understand free text but the answers are known | AI with strict instructions and a knowledge base | WhatsApp chatbot answering price and opening hours questions |
| Needs a live conversation by voice | AI voice agent with a human fallback | Answering calls and booking appointments |
| Involves money decisions, complaints or anything sensitive | A person, with automation doing the prep | Refunds, disputes, custom quotes |

Plain automation is cheaper to run and easier to trust, so use AI only where the task really needs language understanding. If you want to see what a "fixed steps" automation looks like, my post on [GoHighLevel missed call text back](/blog/gohighlevel-missed-call-text-back/) is a good example: someone calls, nobody answers, a text goes out automatically. No AI needed.

## The first automations I see score highest

From the method above, these usually rise to the top for small businesses, especially in Nigeria where most customer conversations happen on WhatsApp:

1. **First reply to new enquiries** on WhatsApp, Instagram or web forms, with prices, location and a booking link.
2. **Booking confirmations and reminders**, ideally with "reply 1 to confirm, 2 to reschedule".
3. **Lead capture into one place**, so every enquiry from ads, forms and DMs lands in one CRM or sheet with a source tag.
4. **Missed call follow up**, a message to anyone whose call you could not pick up.
5. **Review requests** after a completed visit or delivery.

If phone calls are your biggest gap, a voice receptionist may score highest instead. My [AI receptionist for hair salons](/blog/ai-receptionist-for-hair-salon/) post shows how much detail that build needs before it is ready.

## Common mistakes

- **Automating a messy process.** If your team does the task three different ways, automation will copy the mess. Agree the steps first, on paper.
- **Starting with five automations at once.** Build one, run it for two weeks, fix what breaks, then start the next.
- **No owner.** Someone on your team should check the automation's log or results weekly. Automations fail quietly when a password changes or an app updates.
- **No way out to a human.** Every customer facing automation needs a path to a real person.
- **Ignoring the data.** If your bookings live in a paper diary, the first job is moving them into a digital calendar. That step alone often saves time.

## A quick checklist before you build

Copy this and fill it in for your top task:

```text
Task: _______________________________
Trigger (what starts it): ___________ e.g. "new WhatsApp message", "form submitted"
Steps today (in order): 1. ____ 2. ____ 3. ____
Apps involved: ______________________
Exceptions (when a person must step in): ____________
Who checks it weekly: _______________
How we will know it works: __________ e.g. "every lead gets a reply within 2 minutes"
```

If you can fill in every line, the task is ready to automate. If you cannot fill in the trigger or the steps, it is not ready yet. Tools like [n8n](https://docs.n8n.io/) and Make.com both start from that same trigger plus steps idea, so this sheet becomes the build plan.

## Your next step

Do the 30 minute list this week, score it, and pick the top task. If your top task is WhatsApp replies, you can see the kind of build I do in my [WhatsApp automation project](/work/whatsapp-automation/). If you would rather I score your list with you and build the first automation, [tell me about it](/#contact).
