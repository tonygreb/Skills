# Web design and marketing pillars

Six pillars. Each one names the artifact it produces, the weekly practice that keeps it honest, and the sign it has slipped. Use them to plan a week or to review a site. They sit under the skills in this repo: copy and pages in [`conversion-design-system`](../skills/conversion-design-system/SKILL.md), motion in [`ui-animate`](../skills/ui-animate/SKILL.md), the public front door in [`no-login-lead-hub`](../skills/no-login-lead-hub/SKILL.md), enrollment in [`cold-to-client-funnel`](../skills/cold-to-client-funnel/SKILL.md), and outbound in [`warm-outbound-8-desks`](../skills/warm-outbound-8-desks/SKILL.md).

A week that tries to "work on all six" works on none. Pick the pillar whose artifact is missing.

## 1. Offer and direct-response copy

**Outcome:** a stranger can repeat the promise, the buyer, and the ask after one screen.

**Artifacts**

- Offer sheet: buyer, not-for, promise, mechanism in three steps, deliverables, price, risk reversal, deadline.
- First screen: the same nouns as the ad or the subject line that sent them.
- A pitch that can pass the 1–100 audit in [`cold-to-client-funnel`](../skills/cold-to-client-funnel/SKILL.md).

**Weekly practice:** read the live first screen out loud next to the top ad or the top email subject. Rewrite the one that drifted.

**Quality bar:** one action. Numbers and named deliverables. Proof next to the claim it supports. No invented testimonials.

**Slip:** a second product appears in the hero "while we are here." Adjectives replace the price. The headline could sit on a competitor's site unchanged.

## 2. Design systems and brand tokens

**Outcome:** a new page can be built from tokens without inventing a color.

**Artifacts**

- Six colors: canvas, surface, inverse, ink, muted ink, action, plus action ink if action fails contrast on its own.
- Type scale: 14 / 16 / 18 / 24 / 40 / 64, body line-height 1.4, display 1.05.
- Space on an 8px base. One radius. One shadow or none.
- Motion tokens from [`ui-animate`](../skills/ui-animate/SKILL.md): `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`, durations for button, dropdown, and modal.
- A Figma library or a CSS variables file that matches the brief in [the gallery playbook](design-reference-galleries.md).

**Weekly practice:** a new section uses only existing tokens. If it needs a new color, replace an old one or refuse the section.

**Quality bar:** the mobile frame and the desktop frame share tokens. Primary and secondary actions are distinguishable in grayscale.

**Slip:** a one-off hex, a second button radius, `transition: all`, or a marketing page whose type scale is "whatever the component shipped with."

## 3. CRO and funnel architecture

**Outcome:** one path from first visit to enrolled buyer, with a deadline and a daily job where the path is a cohort.

**Artifacts**

- One front door: free training, webinar, or the $27 5-day challenge. Not two in the same week.
- Page order from the conversion skill: navbar, hero, problem, mechanism, proof, included, offer, objections, final action.
- The 7-day trial, one job a day, with the price and a working cancel path on day 7.
- A scoreboard: front-door entries, day-1 completion, day-5 attendance, core enrollments, refunds.

**Weekly practice:** read the scoreboard. A red number stops traffic until the step that produces it is fixed.

**Quality bar:** message match from the ad into the hero into the checkout. The deadline has a clock time and a timezone. Catch-up is 24 hours, then the room closes.

**Slip:** a popup that asks for an email before the lesson's action. Checkout copy that introduces a new promise. A trial that hides cancel.

## 4. Paid creative testing and message match

**Outcome:** every ad and the page it feeds say the same thing, and losers are killed on a schedule.

**Artifacts**

- A test card: audience, promise (the exact line), creative, landing URL, the one number that ends the test (cost per front-door entry, or another single number you write down before spend).
- Three live variants that change the promise or the proof, not the button color.
- A kill log: variant, spend, result, kept or killed, date.

**Weekly practice:** open the ad and the landing hero side by side. If the nouns differ, pause the ad or change the hero before you add budget. Kill the loser. Do not "give it another week" without a written reason.

**Quality bar:** the creative still communicates with the sound off. The landing page's first screen repeats the promise. Spend stays inside a number set before the test.

**Slip:** a new variant every day with no kill. A landing page reused for three different promises. A winner declared on a handful of clicks.

## 5. SEO, AEO, and performance

**Outcome:** a page can be found, quoted accurately by an answer engine, and used on a phone.

**Artifacts**

- One primary query per URL, written at the top of the draft, matched by the title and the H1.
- A 40–60 word answer directly under the H1 for the query the page exists to answer.
- Internal links that use the destination's promise as the anchor, not "learn more."
- OG image from [ogimage.gallery](https://ogimage.gallery)'s standard: one line, readable small, high contrast.
- Performance notes: LCP image has dimensions and a modern format, fonts are limited to the type scale, motion stays on `transform` and `opacity`.

**Weekly practice:** pick one URL. Read the title, the H1, and the 40-word answer against the query. Fix the one that lies. Check the page on a phone over a slow connection only when the template changed.

**Quality bar:** the answer under the H1 is true and specific. The page does not publish a FAQ that the body never supports. Core files are not blocked on a 300ms animation.

**Slip:** five URLs chasing the same query. A FAQ written for robots. An OG image that is a screenshot of the whole hero.

## 6. Lifecycle retention and attribution

**Outcome:** you know which front door produced the customer, and a buyer hears from you on purpose after they pay.

**Artifacts**

- A source on every enrollment: front door, creative or email id, affiliate id if any.
- The member affiliate rules from the funnel skill: 50% of collected front-door revenue, after the refund window, unique links, no self-referral.
- A post-purchase sequence that continues the mechanism (the 7-day trial jobs), not a newsletter of unrelated tips.
- A refund note that names the reason in the customer's words, grouped weekly.

**Weekly practice:** reconcile enrollments to sources. Anything labeled "direct" that you cannot explain gets a tracking fix before the next send. Read refunds. If the same reason appears twice, the offer sheet or day-1 job changes.

**Quality bar:** a referred buyer lands on the same front door as everyone else. Opt-outs stick. The scoreboard's affiliate column matches the payout tool.

**Slip:** a second secret discount page for affiliates. A weekly email with no job in it. Revenue reported with no source. Commission paid before the refund window closes.

## Weekly selection

| If this is missing | Work this pillar |
| --- | --- |
| The promise changes depending on who is writing | 1. Offer and copy |
| Pages look related only by accident | 2. Tokens |
| Traffic has nowhere consistent to go | 3. Funnel |
| Spend is on without a kill rule | 4. Paid tests |
| The page is slow, untitled, or unquotable | 5. SEO, AEO, performance |
| You cannot say where customers came from | 6. Retention and attribution |

Write the week's artifact at the top of the scoreboard before you start. A pillar with no artifact at the end of the week did not get worked.
