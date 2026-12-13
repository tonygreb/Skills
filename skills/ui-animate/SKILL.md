---
name: ui-animate
description: >-
  Add purposeful UI motion with a fixed decision order: frequency gate,
  purpose, cheapest tool from CSS through Motion, compositor-safe properties,
  curve and duration, interrupts, then exits. Use when animating a component,
  reviewing motion, or when asked for micro-interactions, hover, modals,
  drawers, or springs.
metadata:
  author: Tony Grebmeier
  version: "1.0"
---

# UI motion

Decide whether the element should move. Then write the smallest animation that survives a strict review. The decision order comes from Emil Kowalski's animate philosophy ([ui-skills.com/skills/emilkowalski/animate](https://ui-skills.com/skills/emilkowalski/animate), [github.com/emilkowalski/skills](https://github.com/emilkowalski/skills)). Extend motion tokens that already exist in the project. Add a second easing system only when the project has none.

If this skill is invoked with no element, ask which element moves and how often the user sees it. Do not sketch motion "for later."

## Decision order

Run the seven steps in order. Steps 1 and 2 can end the task with zero animation. That is a correct result.

1. Frequency gate
2. Purpose
3. Simplest tool, CSS first, Motion last
4. Properties
5. Curve and duration, or a spring
6. Interrupts
7. Exits

Reduced motion and the fine-pointer hover query ship in the same change as the animation.

## 1. Frequency gate

| How often it happens | Decision |
| --- | --- |
| 100+ times a day, or any keyboard-initiated action | No animation. Instant state change. Stop. |
| Tens of times a day (hover, list move, command highlight) | 100–140ms, opacity or a 1–2px translate, or nothing |
| Occasional (modal, drawer, toast, menu) | Standard motion from the tables below |
| Rare or first-time (first success, onboarding) | Delight is allowed here only |

Keyboard shortcuts, command palettes, and anything a person hammers while working get no enter/exit animation. Say so in one sentence and implement the instant alternative.

## 2. Purpose

Name one purpose before choosing a tool:

- **Feedback** — the interface heard the user
- **Orientation** — where something came from or went
- **State** — a change is legible
- **Continuity** — content would otherwise teleport
- **Explanation** — marketing or onboarding only
- **Delight** — rare tier only

If you cannot name one, do not animate. Data the user is reading stays still. Decorative pointer-tracking stays on marketing surfaces.

## 3. Simplest tool

Stop at the first row that covers the need.

| Need | Tool |
| --- | --- |
| Hover, press, color, a class-toggled state | CSS `transition` on named properties |
| Enter on first render, no JS | CSS `@starting-style` |
| A fixed sequence that must stay smooth while the page loads | CSS animation on `transform` / `opacity` |
| Play, reverse, or cancel from script, no library | Web Animations API (`element.animate()`) |
| Springs, gestures, exit choreography, interruptible values | Motion (`motion.dev`) |

A fade does not justify a motion dependency. A toast, menu, or dialog also needs focus management; motion does not replace that.

## 4. Properties

Animate `transform`, `opacity`, and `clip-path` only. Those stay off the layout path. `width`, `height`, `margin`, `padding`, `top`, `left`, and `right` reflow the page. Leave them alone.

- Pop and enter from `scale(0.95)` inside the range `scale(0.9)` to `scale(0.97)`, plus `opacity: 0`. `scale(0)` is banned. Nothing usable pops out of a point.
- Set `transform-origin` on the trigger for menus, popovers, and tooltips. Modals stay centered; they are not anchored to a button.
- Prefer `translateY(8px)` or a percentage of the element over a magic pixel distance copied from another component.
- In Motion, animate `x`, `y`, `scale`, and `opacity` as independent props on versions that hardware-accelerate them. If the installed Motion is older and drops frames, animate a single `transform` string.

```css
.popover {
  transform-origin: var(--transform-origin, top center);
  transition:
    transform 180ms var(--ease-out),
    opacity 180ms var(--ease-out);
}
.popover[data-state="closed"] {
  opacity: 0;
  transform: translateY(4px) scale(0.96);
}
```

## 5. Curve and duration

| Situation | Curve |
| --- | --- |
| Entering or leaving | `--ease-out` |
| Moving across the screen | `--ease-in-out` |
| Hover and color | `ease` |
| Marquee, indeterminate progress | `linear` |

```css
:root {
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
}
```

`ease-in` is banned on UI. It delays the moment the user is watching. The CSS keyword `ease-out` is weaker than `--ease-out`; use the custom curve for deliberate motion.

| Element | Duration |
| --- | --- |
| Button press | 100–160ms |
| Tooltip, small popover | 125–200ms |
| Dropdown, select | 150–250ms |
| Modal, drawer, sheet | 200–500ms |

Everyday UI stays under 300ms. Modals, drawers, sheets, and toasts are the exception, and they still start moving immediately via the ease-out curve. A dropdown at 180ms feels more responsive than the same dropdown at 400ms.

Stagger list items 30–80ms. Cap the stagger so the last item still finishes near 300ms. Ten items at 80ms is a queue, not a list; use 30–40ms.

Use a spring when the user is dragging, when a gesture can reverse, or when a rare success should feel alive:

```js
{ type: "spring", duration: 0.45, bounce: 0.2 }
```

Keep `bounce` between `0.1` and `0.3`. Most UI gets no bounce. Bounce belongs to drag-to-dismiss and rare delight.

## 6. Interrupts

- Use transitions for anything the user can fire twice in a second (toggles, toasts, hovers). Transitions retarget from the current value. Keyframes restart and flicker.
- Use springs for gestures so velocity carries through the interruption.
- Hold-to-confirm: slow and `linear` while the user is committing (about 1.5–2s), then 160–200ms `--ease-out` on release.

## 7. Exits

Leave along the same path used to enter. A drawer that enters from the right leaves to the right. A toast that rises from the bottom sinks to the bottom.

## Accessibility, in the same change

Reduced motion keeps the fade and drops the travel. It does not strip every transition.

```css
@media (prefers-reduced-motion: reduce) {
  .popover {
    transition: opacity 180ms var(--ease-out);
  }
  .popover[data-state="closed"] {
    transform: none;
  }
}

@media (hover: hover) and (pointer: fine) {
  .card:hover {
    transform: translateY(-2px);
  }
}
```

Touch fires `:hover` on tap. Hover motion stays inside `@media (hover: hover) and (pointer: fine)`.

```jsx
const reduce = useReducedMotion();
const hiddenY = reduce ? 0 : 8;
```

## Reject before you ship

| Reject | Ship instead |
| --- | --- |
| `transition: all` | The exact properties |
| `scale(0)` | `scale(0.9–0.97)` and opacity |
| `ease-in` on UI | `--ease-out` |
| Layout properties (`width`, `top`, …) | `transform`, `opacity`, `clip-path` |
| Animation on a 100+/day or keyboard action | An instant change |
| UI longer than 300ms without being a modal, drawer, sheet, or toast | A value from the duration table |
| Ungated `:hover` motion | The fine-pointer media query |
| Missing `prefers-reduced-motion` | Opacity-only fallback |
| Every item entering together | 30–80ms stagger |

## What you return

The code, then three short lines:

- **Gate:** frequency tier and the one purpose. Name anything you refused to animate.
- **Ingredients:** tool, properties, curve, duration or spring.
- **Feel check:** what to play back (a gesture on a device, a spring at the bounce bounds, a stagger with ten items). Skip this line when the motion is a simple opacity transition.
