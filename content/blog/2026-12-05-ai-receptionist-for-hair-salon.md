---
title: AI receptionist for hair salon bookings, a practical setup guide
date: 2026-12-05
description: How an AI receptionist for a hair salon should answer calls, match services to the right stylist and time, and know when to pass a caller to a human.
tags: Voice AI, Business
---

An AI receptionist for hair salon owners answers the phone while your stylists have their hands in someone's hair, books the right service with the right stylist for the right length of time, and passes anything tricky to a person. The phone part is easy to set up. The part that decides whether it works is the service menu: how long each service takes, who can do it, and what the AI is allowed to promise.

Below is the build spec I would hand to a salon owner or an agency: what the AI should handle, how to describe your services, a prompt you can adapt, and the mistakes I see most.

## Why salons need a different setup from other businesses

A dentist books a "check up" that is always 30 minutes. A salon books "a wash and blow dry with Tola", "knotless braids, mid back length" or "colour correction, first visit". Those take very different amounts of time, and not every stylist does every service. A generic receptionist that just "books a slot" will squeeze a two hour service into a 45 minute gap. The salon version needs three extra things:

- **Service durations**, so it books enough time.
- **Stylist skills**, so it books the right person.
- **Clear rules for anything that needs a consultation**, so it does not quote a price or time it cannot keep.

## What an AI receptionist for a hair salon should handle

Before building anything, decide what the AI owns and what goes to a human. This is the table I start with. Adjust it to your salon.

| Caller wants to... | AI handles it? | What happens |
| --- | --- | --- |
| Book a standard service (cut, wash, blow dry, retouch) | Yes | Checks the calendar, books, confirms by message |
| Move or cancel an existing booking | Yes | Finds the booking by phone number, offers new times |
| Ask hours, location, parking, prices "from" | Yes | Answers from the prompt |
| Book colour correction, bridal, or a first time chemical service | Partly | Takes details, books a consultation, not the full service |
| Complain about a past visit | No | Takes a message or transfers to the manager |
| Ask for a discount or a special favour | No | Takes a message for the owner |
| Anything it is not sure about | No | Offers a callback, never guesses |

The "partly" row matters: long or risky services are where a wrong booking costs the most.

## Describe your service menu so the AI books it right

Most of the setup time goes here. The AI and its booking tool need a structured menu, not a price list copied from a poster. For example:

| Service | Duration | Who can do it | Notes the AI must say |
| --- | --- | --- | --- |
| Wash and blow dry | 45 min | Any stylist | None |
| Ladies cut and style | 60 min | Tola, Ada | None |
| Silk press | 90 min | Ada | "Please come with hair washed if you can" |
| Knotless braids, mid back | 4 hours | Kemi, Ruth | "Hair extensions are included" or "Bring your own", whichever is true |
| Colour, root retouch | 90 min | Tola | Needs a patch test if new to colour |
| Colour correction | Consultation, 20 min | Tola | Never quote a price on the phone |

These names and times are an example only. Use your own. Two rules that save trouble:

1. **Put buffer time into the duration**, not into the AI's head. If a 4 hour braid service really needs 4 hours 30 minutes with setup, the calendar entry should say 4 hours 30 minutes.
2. **Store "who can do it" in the booking system** so the availability check only returns slots for qualified stylists. The AI should never be the thing that decides who is skilled enough.

## The call flow, step by step

Here is how a good salon call goes, in order:

1. Greet the caller with the salon name and ask how it can help.
2. Identify the service. If the caller is vague ("I want to do my hair"), ask one question at a time: style, length, first visit or returning.
3. Ask if they have a preferred stylist. If not, any qualified stylist is fine.
4. Ask for a preferred day and time of day (morning, afternoon, evening).
5. Call the availability tool with service, stylist and date. Offer two options, not five.
6. Take the caller's name and confirm the number they are calling from.
7. Book it, then read back service, stylist, day and time.
8. Tell them a confirmation is coming by WhatsApp or SMS, and end the call.

If any step fails (no slots, tool error, caller confused), the AI offers a callback or a transfer instead of looping.

## A system prompt snippet you can adapt

This is the part of the prompt that handles the salon specific logic. It sits under the usual identity and tone section.

```text
You are the receptionist for [Salon Name] in [Area]. You book appointments.

Services: use ONLY the service list below. Each service has a duration and the
stylists who can do it. Never invent a service, price or stylist.
[paste service table here]

Booking rules:
- Always pass the exact service name to check_availability. Never shorten it.
- If the caller has not had colour with us before, tell them a patch test is
  needed at least 48 hours before, and book the patch test first.
- For colour correction, bridal hair or anything not on the list, book a
  20 minute consultation instead and say a stylist will confirm the price.
- Never give an exact price for braids or colour. Say "from" and the starting price.
- Offer at most two time options at once.

Hand off:
- If the caller is upset, complaining, or asks for the owner, say you will get
  the manager and use transfer_call. If the transfer fails, take a message.
- If you are unsure about anything, offer a callback. Do not guess.

Keep replies short. Ask one question at a time.
```

The 48 hour patch test line is a common salon policy, not a rule I am stating for you. Put in whatever your salon actually does.

## How the booking tools fit together

The voice side and the booking side are separate. The assistant (in Vapi, for example) talks to the caller. When it needs to do something, it calls a tool, and an automation in Make.com or n8n does the work and returns one short answer.

For a salon, I use three tools:

- `check_availability(service, stylist, date)` returns up to two free slots that fit the service duration.
- `book_appointment(service, stylist, start_time, name, phone)` creates the booking and returns a confirmation.
- `transfer_call` sends the caller to the manager's number. Vapi's [transfer call tool](https://docs.vapi.ai/tools/transfer-call) also lets the caller return to the assistant if no one picks up, depending on your phone provider, so test that path with your real number.

I walk through the Make.com side module by module in [how to build an AI receptionist with Vapi and Make.com](/blog/build-ai-receptionist-vapi-make/). The salon version is the same scenario with one change: the availability step looks up the service duration and the list of qualified stylists first, then searches each stylist's calendar for a gap that long.

## Confirmations and reminders on WhatsApp

In Nigeria and much of Africa, clients answer WhatsApp faster than SMS. So after every booking, I send a WhatsApp confirmation with the service, stylist, date, time and the salon's location pin, then a reminder the day before with a simple "reply 1 to confirm, 2 to reschedule".

If your salon already uses GoHighLevel, the same idea applies to calls nobody answers at all: see my [GoHighLevel missed call text back setup](/blog/gohighlevel-missed-call-text-back/).

## What to watch out for

- **Booking long services into short gaps.** Always check duration on the booking side, not in the prompt.
- **Letting the AI quote prices for variable work.** Braids, colour and extensions vary. Say "from" or book a consultation.
- **Noise.** Salons are loud. Hair dryers in the background can make the assistant think the caller is speaking. If callers complain it keeps cutting them off, my post on [fixing a Vapi assistant interrupting callers](/blog/vapi-assistant-interrupting-callers/) covers the settings to change.
- **No human path.** Every salon AI needs a way out to a real person, and a fallback when that person does not answer.
- **Stale stylist schedules.** If a stylist is off and nobody blocks the calendar, the AI will happily book them. Make blocking time off part of the weekly routine.

## Rough setup time

As a general estimate for a single location salon with one booking calendar, not a quote:

| Part | Estimated time |
| --- | --- |
| Service menu and rules agreed with the owner | 2 to 4 hours |
| Assistant prompt, voice and phone number | 3 to 5 hours |
| Booking automation (availability, booking, logging) | 1 to 2 days |
| WhatsApp confirmations and reminders | Half a day to 1 day |
| Testing with real call scenarios | 1 day |

The menu work is the part owners underestimate, and it is what separates a receptionist that fills chairs from one that double books.

## Next step

You can see how I approach voice receptionists in my [AI voice receptionist project](/work/ai-voice-receptionist/). If you run a salon, or you are an agency with salon clients, and you want an AI receptionist set up properly with your real services and stylists, [tell me about it](/#contact).
