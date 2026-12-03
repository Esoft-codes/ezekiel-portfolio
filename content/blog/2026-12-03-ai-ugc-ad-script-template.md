---
title: AI UGC ad script template for avatar ads that sound human
date: 2026-12-03
description: A practical AI UGC ad script template with the five beats, timing by word count, three sample scripts and the HeyGen steps I use so avatar ads sound human.
tags: UGC, AI Avatars, Product Ads
---

A good AI UGC ad script template has five beats: a hook in the first two seconds, a relatable problem, the product shown in use, one piece of proof, and a single clear call to action. Write it the way a person talks to a friend, keep it between 40 and 75 words for a 15 to 30 second ad, and write the camera direction next to each line so the avatar knows what to do with the product.

Below is the template I use for UGC-style ads with AI avatars, three filled-in examples, a timing table, and the checks that stop an avatar ad sounding like a corporate explainer.

## What makes a UGC ad script different from a normal ad script

A normal ad script sells. A UGC script recommends. The viewer should feel they are watching someone who bought the thing and is telling them about it, not a brand reading a features list.

That changes the writing in a few concrete ways:

- **First person, past tense experience.** "I stopped buying three different cleansers" beats "Our cleanser replaces three products."
- **Short sentences with natural breaks.** Avatars handle short sentences much better than long ones with commas.
- **One product, one benefit.** A 20 second ad has room for one idea. Pick the benefit your buyer cares about most and drop the rest.
- **A reason to keep watching every few seconds.** A new line of thought, a product reveal, or a cut to a close-up.

With an AI avatar this matters more. A real creator can rescue a stiff script. An avatar reads exactly what you give it.

## The AI UGC ad script template

Copy it and fill in the brackets. Keep the direction lines: they tell you which shots need the product in hand and which can be the avatar alone.

```text
AD: [product] / [platform] / [length: 15, 20 or 30s]
BUYER: [who is watching, in one line]
ONE BENEFIT: [the single thing this ad sells]

BEAT 1  HOOK (0 to 2s)
Line:      [a statement or question the buyer would say themselves]
Direction: [avatar close-up, product visible or hidden]

BEAT 2  PROBLEM (2 to 6s)
Line:      [the annoying moment the buyer recognises]
Direction: [avatar alone, or B-roll of the problem]

BEAT 3  PRODUCT IN USE (6 to 14s)
Line:      [what I did differently, said simply]
Direction: [avatar holding product, or close-up B-roll]

BEAT 4  PROOF (14 to 20s)
Line:      [something visible or checkable: a detail, a demo, a policy]
Direction: [macro shot or on-screen text]

BEAT 5  CALL TO ACTION (last 3 to 5s)
Line:      [one action, said plainly]
Direction: [product hero shot, offer added as text in the edit]
```

The proof beat is where honesty matters. Use something the viewer can verify: what the product is made of, a feature you can show on camera, a guarantee the brand really offers. Never write invented reviews, star ratings or customer numbers into an AI avatar's mouth. That is not a real testimonial.

## How long should each line be

Timing is the part most people guess. I write to word count, then check it against the generated audio. As a general estimate, a relaxed conversational voice speaks about two to three words per second, so:

| Ad length | Word count (estimate) | Beats to keep |
|---|---|---|
| 15 seconds | 30 to 45 words | Hook, product in use, CTA |
| 20 seconds | 45 to 60 words | All five, proof kept short |
| 30 seconds | 60 to 80 words | All five, with a second B-roll cut |

Voices speak at different speeds, so time the first render and trim from there. If the ad runs long, cut the problem beat first. The hook and CTA are the last things to shorten.

## Three sample UGC ad scripts

These are examples I wrote for this post, not client work. Use them for structure.

### Example 1: skincare serum, 20 seconds

```text
HOOK:    "Okay, I finally found one serum that does the job of three."
PROBLEM: "My shelf was full and my skin still looked tired by noon."
IN USE:  "Now it's two drops in the morning. That's it. It sinks in fast."
PROOF:   "No fragrance, and the ingredients are right on the label."
CTA:     "Link's below if you want to try it."
```

55 words. The proof line points to something the viewer can check on the packaging.

### Example 2: salon booking, 15 seconds

```text
HOOK:    "If you hate calling to book your hair appointment, watch this."
IN USE:  "I just sent them a WhatsApp message and got a slot in under a minute."
CTA:     "Tap the button and book yours."
```

32 words, three beats. This works for a salon that has a WhatsApp booking assistant set up, like the kind I build in [WhatsApp automation](/work/whatsapp-automation/). Only use this script if the booking really works that way.

### Example 3: online course for small business owners, 30 seconds

```text
HOOK:    "Nobody told me running ads would feel like a second job."
PROBLEM: "I was spending my evenings guessing what to post and what to boost."
IN USE:  "This course walks you through one simple ad setup, step by step,
          with templates you can copy."
PROOF:   "Every lesson is short, and you can see the full outline before
          you pay."
CTA:     "Check the outline. Link's below."
```

60 words. Notice the proof is about what the buyer can inspect, not about results other people got.

## Turning the script into an avatar video in HeyGen

Once the script is ready, the production steps are short. This is the order I follow in HeyGen when the product needs to appear in the avatar's hands:

1. **Pick an avatar that looks like your buyer's peer.** A UGC ad works when the presenter feels like someone the viewer might follow. If you sell in Lagos, a presenter and voice that sound local will usually read more natural than a generic studio look.
2. **Use Product Placement for in-hand shots.** HeyGen's [Product Placement tool](https://help.heygen.com/en/articles/12704854-product-placement-combine-a-product-with-an-avatar-in-a-video) combines your product photo with an avatar, gives you four combined images to choose from, then animates the chosen one with Avatar IV. HeyGen notes it works best with handheld or small products. Larger items can come out scaled down.
3. **Feed it a clean product image.** The same rule as in my post on [keeping a product consistent in Google Flow](/blog/keep-product-consistent-google-flow/): a clean packshot on a plain background gives you a product that still looks like the real one.
4. **Paste one beat at a time if you can.** Shorter generations are easier to fix. If the delivery on the hook is off, you regenerate four seconds, not thirty.
5. **Use Custom Motion sparingly.** A short motion prompt like "raises the bottle slightly toward camera, small smile" helps on the product beat. On other beats, leaving it blank lets HeyGen apply natural movement that fits the line.
6. **Record your own read for tricky lines.** HeyGen lets you upload or record audio, and Voice Mirroring matches the chosen voice to your recording's tone. This is the fastest fix when the avatar stresses the wrong word.
7. **Cut in B-roll and add text in the edit.** Product close-ups from Flow or real footage, captions, the price and the offer all go on in the editor.

## Common mistakes

- **Writing like a brand.** "Introducing our award-winning formula" kills the UGC feel in one line. Read the script out loud. If you would not say it to a friend, rewrite it.
- **A slow hook.** "Hi guys, so today I want to talk about" spends two seconds saying nothing. Start on the point.
- **Fake proof.** Invented testimonials, star ratings or "10,000 happy customers" from an avatar are dishonest, and on Meta, ads made with generative AI tools can be labelled automatically with an [AI info label](https://www.facebook.com/business/help/1010479435004531). Write proof that survives a viewer knowing it is AI.
- **Too many benefits.** Three benefits in 20 seconds means none of them land. Make three ads instead and test them.
- **Long, comma-heavy sentences.** These are where avatar delivery sounds flattest. Split them.

## Test hooks, not whole ads

The cheapest way to improve a UGC campaign is to keep beats two to five fixed and write four or five hooks. With an avatar, each new hook is a short regeneration, not a new shoot. Keep the winner, then test the CTA.

You can see the presenter side of this work on my [AI avatar presenters](/work/ai-avatar-presenters/) page and the product side on [AI product ads](/work/ai-product-ads/).

## Get your UGC ads made

If you want a set of UGC-style ads for your product or your agency's clients, written to this template and produced with AI avatars, [tell me about it here](/#contact). Send the product, the platform and who you are selling to, and I will come back with hook options.
