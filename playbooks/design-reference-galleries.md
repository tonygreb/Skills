# Design reference galleries

The lookup shelf for [`conversion-design-system`](../skills/conversion-design-system/SKILL.md) and the [powerhouse designer prompts](../prompts/powerhouse-designer.md). Open the gallery that matches the asset, save three benchmarks, and borrow structure only.

## How to use a benchmark

For each reference, write one line:

```text
<url> — <the structural move: section order, density, where the action sits, how proof is placed>
```

Do not download their images into a client file. Do not reuse their headlines, illustrations, or logos. If a layout only works because of a photograph you do not have, it is not a useful benchmark.

Cap a project at six references. More than that and the asset turns into a collage.

## The ten galleries

| Gallery | Use it for | What to notice |
| --- | --- | --- |
| [land-book.com](https://land-book.com) | Full landing pages | Section order, how fast the first action appears, how long the page stays on one offer |
| [supahero.io](https://supahero.io) | Heroes | Headline length, what sits beside the action, whether proof is on the first screen or delayed |
| [pricingpages.design](https://pricingpages.design) | Pricing | How many tiers, which tier is marked default, where the objection answers sit relative to the price |
| [socialproofexamples.com](https://socialproofexamples.com) | Proof | Whether the proof is a result, a logo, a quote, or a number, and which claim it is parked under |
| [reallygoodemails.com](https://reallygoodemails.com) | Email | Subject and first line, how many asks, whether the preheader adds information |
| [deck.gallery](https://deck.gallery) | Decks | Whether the slide title is a sentence, how dense the body is, where the evidence was exiled to |
| [posts.design](https://posts.design) | Social posts | The first line, the crop, whether the post still works without the caption |
| [adfolio.design](https://adfolio.design) | Ads | The promise in the creative, the offer in the creative, and whether a landing page could repeat those nouns |
| [navbar.gallery](https://navbar.gallery) | Navigation | Link count, whether the action is a button or a text link, what got left out |
| [ogimage.gallery](https://ogimage.gallery) | Link previews and OG images | Word count, contrast, whether the type would survive a small card in a feed |

## ui-skills.com

[ui-skills.com](https://ui-skills.com) is the shelf for interface craft, separate from the conversion galleries. The motion skill in this repo follows Emil Kowalski's animate decision order:

- Skill page: [ui-skills.com/skills/emilkowalski/animate](https://ui-skills.com/skills/emilkowalski/animate)
- Source repo: [github.com/emilkowalski/skills](https://github.com/emilkowalski/skills)

Use that pair when the question is "should this move, and with what curve." Use the ten galleries when the question is "what is on the page, and in what order." The local operating version is [`ui-animate`](../skills/ui-animate/SKILL.md). Install Emil's original when you want his recipes verbatim:

```bash
npx skills add emilkowalski/skills --skill animate -a claude-code
```

## Figma MCP, write to canvas

The brief is the deliverable. A paragraph that says "make it clean and modern" is not a brief. The template to fill is in [prompt 4 of the powerhouse designer pack](../prompts/powerhouse-designer.md).

### What has to be true before the agent writes frames

1. A live Figma file URL the user can open, and edit access for the account connected to the MCP.
2. Figma MCP connected in the client (Claude, Cursor, or another host that speaks MCP). The official server is Figma's Dev Mode MCP. The host's tool list should include a tool that can create or edit nodes on a file, not only read selection context.
3. The brief filled in: grid, surface and palette, every frame, every card and chart with real values, three benchmark URLs.

### What the agent owes the canvas

| Brief line | What gets created |
| --- | --- |
| Root frame | One desktop frame (1440 wide) and one mobile frame (390 wide), Auto Layout vertical |
| Grid | Content width 1120 on desktop, margins and gutters as written, 8px base unit |
| Surface and palette | Paint styles or explicit hex fills. Six colors plus one radius. One shadow or none |
| Each frame | `layoutMode` VERTICAL or HORIZONTAL, padding, `itemSpacing`, HUG or FILL on both axes |
| Children | Real text. No lorem. Sizing HUG or FILL, not a dragged width that fights the layout |
| Cards and charts | Only the ones named in the brief, with the numbers from the brief |

Auto Layout properties the writer should set:

- `layoutMode`: `HORIZONTAL` or `VERTICAL`
- `paddingTop`, `paddingRight`, `paddingBottom`, `paddingLeft`
- `itemSpacing`
- `primaryAxisAlignItems`: `MIN`, `CENTER`, `MAX`, `SPACE_BETWEEN`
- `counterAxisAlignItems`: `MIN`, `CENTER`, `MAX`
- `layoutSizingHorizontal` and `layoutSizingVertical`: `FIXED`, `HUG`, or `FILL`

Nested cards are Auto Layout frames. Groups of absolutely positioned layers are a failed write.

### When the write cannot happen

Send the filled brief back unchanged and end with:

```text
Connect Figma MCP on this file, then I will write the frames.
```

Do not substitute an image export, a HTML mock, or a "description of the Figma file" and call it written.

### After the write

Reply with the frame names and the file URL. Then run the five-line critique from the conversion skill: message match, first-screen action, proof placement, specificity, mobile.

## A short session

1. Name the asset.
2. Open one gallery from the table. Save three lines in the benchmark format.
3. Write the copy.
4. Fill the Auto Layout brief.
5. Write the frames, or hand back the connect line.
6. Critique in five lines.
