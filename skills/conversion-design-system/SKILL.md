---
name: conversion-design-system
description: >-
  Design conversion-focused websites, landing pages, emails, ads, and decks
  using ten curated galleries and a Figma MCP Auto Layout brief. Use when
  building or critiquing a page, email, ad, pricing section, navbar, social
  post, OG image, or slide deck, or when a design must be written onto a
  live Figma canvas.
metadata:
  author: Tony Grebmeier
  version: "1.0"
---

# Conversion design system

Build the asset. Open the matching gallery first, steal structure only, then write a brief concrete enough that Figma MCP can place Auto Layout frames on a live file.

Related: [powerhouse designer prompts](../../prompts/powerhouse-designer.md), [gallery directory](../../playbooks/design-reference-galleries.md), [six pillars](../../playbooks/web-design-and-marketing-pillars.md).

## When this runs

Use it for a landing page, hero, pricing block, navbar, email, ad, social post, Open Graph image, or deck. If the user only wants motion, switch to `ui-animate`.

## Inputs to lock before pixels

Ask only for what is missing. Infer the rest from the offer and say what you assumed.

| Input | Required |
| --- | --- |
| Asset type | Yes |
| One reader and one action | Yes |
| Offer (what they get, price if it exists, deadline if it exists) | Yes |
| Proof you are allowed to use (numbers, quotes, logos, screenshots) | Yes, or an explicit "no proof yet" |
| Brand tokens if they exist (type, color, radius, spacing) | Use them; otherwise propose a 6-color palette and stop inventing more |
| Live Figma file URL | Required only when the deliverable is a canvas |

One asset, one action. A page that asks for a demo and a purchase and a newsletter subscribe gets split until one action is primary.

## Gallery first

Open the one gallery that matches the asset. Save three benchmarks. Record the URL and the structural move (section order, density, how proof sits next to the claim). Recreate none of the pixels, copy, logos, photography, or illustrations.

| Asset | Open first |
| --- | --- |
| Full landing page | [land-book.com](https://land-book.com) |
| Hero | [supahero.io](https://supahero.io) |
| Pricing | [pricingpages.design](https://pricingpages.design) |
| Proof, logos, testimonials | [socialproofexamples.com](https://socialproofexamples.com) |
| Email | [reallygoodemails.com](https://reallygoodemails.com) |
| Deck | [deck.gallery](https://deck.gallery) |
| Social post | [posts.design](https://posts.design) |
| Ad | [adfolio.design](https://adfolio.design) |
| Navbar | [navbar.gallery](https://navbar.gallery) |
| OG / link preview image | [ogimage.gallery](https://ogimage.gallery) |

If the asset needs a second pattern (a landing page with a pricing section), open that gallery second. Cap research at six references total.

## Conversion rules

Apply these in order. They outrank taste.

1. **Message match.** The ad, email subject, or talk title and the first screen use the same promise. Paraphrase is a miss.
2. **First screen.** Name the reader, the outcome, and the action. Put the primary action in the navbar and again at the end of the first screen.
3. **Proof sits on the claim it supports.** A logo row under a vague hero is decoration. A number next to the sentence it proves is proof.
4. **One mechanism.** Explain why this works in a short sequence the reader can repeat. Three steps, named, with a result on each.
5. **Objections in the order the reader hits them.** Price, time, fit, risk. Answer each in a sentence next to the thing that raised it.
6. **Pricing.** Three tiers maximum. One tier marked as the default. The default is the offer you actually want sold. Annual versus monthly only when both prices are real.
7. **Specifics.** Numbers, time spans, and named deliverables. Adjectives ("powerful", "seamless", "next-gen") get cut.
8. **Mobile.** Design the 390-wide frame first. The primary action stays visible on the first screen or immediately after the first proof block. Tap targets at least 44px.
9. **Email.** One job, one link style, preheader that continues the subject instead of repeating it. The first line is the point, not "I hope this finds you well."
10. **Ads and posts.** The first line is the promise. The creative and the landing headline share nouns. The frame still works with the sound off and with the logo covered.
11. **Decks.** One idea per slide. Slide title is a sentence, not a label. The appendix holds evidence; the room-facing slides hold the decision.
12. **OG image.** Readable at 120px tall. One line, high contrast, no essential type inside the outer 8% of the frame.

## Section order for a landing page

Use this order unless a benchmark shows a reason to move one block. State the reason.

1. Navbar: wordmark, at most four links, one action.
2. Hero: promise, one-sentence mechanism, primary action, secondary text action, one proof fragment.
3. Problem in the reader's words.
4. Mechanism (three steps).
5. Proof (result, then who, then the quote).
6. What is included.
7. Pricing or the single offer.
8. Objections.
9. Final action that repeats the hero promise.
10. Footer: legal, contact, the same action again only if the page is long.

Cut a section that has nothing to say. Do not add a blog, a second product, or a manifesto to fill space.

## Figma MCP Auto Layout brief

When a live Figma URL is in play and Figma MCP can write to that file, do not stop at a description. Create the frames. When MCP is not connected, hand back the brief below and this line: "Connect Figma MCP on this file, then I will write the frames."

Fill every heading. "TBD" is a failed brief.

```text
FIGMA AUTO LAYOUT BRIEF

File: <live Figma URL>
Page: <page name>
Root frame: <name> / <width>x<height> / layout: VERTICAL / padding: 0 / item spacing: 0

Grid
- Desktop 1440, content width 1120, 12 columns, margin 80, gutter 24
- Mobile 390, content width 358, margin 16, gutter 16
- Base unit 8. Type scale: 14 / 16 / 18 / 24 / 40 / 64. Line height 1.4 body, 1.05 display.

Surface and palette
- Canvas: <hex>
- Surface: <hex>
- Inverse surface: <hex>
- Ink: <hex>
- Muted ink: <hex>
- Action: <hex>
- Action ink: <hex>
- Radius: <px>. Shadow: one elevation only, or none.

Frames to create (Auto Layout only, top to bottom)
1. <Frame name>
   - layoutMode: VERTICAL | HORIZONTAL
   - width mode: FIXED | HUG | FILL
   - height mode: HUG
   - padding: T R B L
   - itemSpacing: <px>
   - primaryAxisAlignItems / counterAxisAlignItems
   - fill: <hex>
   - children, in order, each with role, exact text, text style, and FILL or HUG

Cards and charts (exact, not "some cards")
- Card "<name>": contents, number, label, fill, radius
- Chart "<name>": type, series, min/max, what the reader should conclude in one sentence
- Omit any card you cannot fill with a real value

Benchmarks
- <url> — structural move to borrow
- <url> — structural move to borrow
- <url> — structural move to borrow

Do not place
- Absolute-positioned text
- More than one primary button style
- Stock photos of handshakes, dashboards with fake Latin, or borrowed logos
```

Auto Layout mapping the MCP should execute:

| Brief line | Figma property |
| --- | --- |
| VERTICAL / HORIZONTAL | `layoutMode` |
| padding T R B L | `paddingTop` `paddingRight` `paddingBottom` `paddingLeft` |
| item spacing | `itemSpacing` |
| FIXED / HUG / FILL | `layoutSizingHorizontal` and `layoutSizingVertical` |
| packed start, center, end, space between | `primaryAxisAlignItems`: MIN, CENTER, MAX, SPACE_BETWEEN |

Nested cards are Auto Layout frames, not groups of absolute layers. Text is real copy. Charts are real values or they are omitted.

## What you return

1. Asset type, reader, action, and the assumptions you made.
2. Three benchmark URLs and the structural move from each.
3. The section or frame list with final copy in place.
4. The filled Auto Layout brief.
5. The Figma URL of the frames you wrote, or the one-line connect instruction.
6. A five-line critique: message match, first-screen action, proof placement, specificity, mobile.

## Stop

Stop and ask when the offer is unnamed, when proof would have to be invented, or when two actions are both "primary." Inventing testimonials, client logos, revenue numbers, or star ratings is a failed run.
