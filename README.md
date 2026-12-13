# Skills

A working library of AI skills, prompts, and playbooks for Tony Grebmeier. Each skill is a procedure an agent can run: a folder with a `SKILL.md`, YAML frontmatter (`name`, `description`), and instructions written so Claude Code and `npx skills` can load them.

The skills follow the [Agent Skills specification](https://agentskills.io/specification). Prompt packs are for Claude Projects and ChatGPT custom GPTs. Playbooks are the reference shelves those skills point at.

## Quick start

### Claude Code

From the project that should receive the skills:

```bash
# Install the whole library and point it at Claude Code
npx skills add tonygreb/skills -a claude-code

# Or install one skill
npx skills add tonygreb/skills --skill ui-animate -a claude-code
```

Claude Code reads skills from `.claude/skills/<name>/SKILL.md` in a project and from `~/.claude/skills/<name>/SKILL.md` for your user. The CLI above writes them into the location it tracks for that agent. After they are installed, ask for the job in normal language ("animate this menu", "organize this folder", "score this pitch"). The `description` in the frontmatter is how the agent decides the skill applies.

To try a skill without installing it:

```bash
npx skills use tonygreb/skills@ui-animate --agent claude-code
```

Omit `--agent` to print the prompt instead of launching an agent.

### ChatGPT

ChatGPT does not load this repo's frontmatter on its own. Paste a prompt pack into a Project or a custom GPT:

| Pack | Paste into custom instructions |
| --- | --- |
| [Powerhouse designer](prompts/powerhouse-designer.md) | Prompt 1, then use prompts 2–4 as the messages |
| [Execution partner](prompts/execution-partner.md) | Prompt 1, then use prompts 2–8 as the messages |
| [Funnel and pitch](prompts/funnel-and-pitch.md) | Paste the one prompt that matches the job |

You can also paste a single `SKILL.md` body into a Project when you want that procedure for one thread. Replace every `<angle bracket>` before you send a prompt.

### npx skills

Requires Node.js 22.20 or later. Run it inside the project that should gain the skills.

```bash
npx skills add tonygreb/skills
npx skills add tonygreb/skills --skill safe-folder-organizer
npx skills list
npx skills find
```

The CLI detects installed agents (Claude Code, Cursor, Codex, and others) and asks where to put the files. Add `-g` to install for every project on the machine. Add `-a claude-code` to skip the prompt and target Claude Code.

Discovered layout in this repo:

```text
skills/<slug>/SKILL.md
```

`name` in the frontmatter matches `<slug>`.

## Skills

| Skill | Use it when |
| --- | --- |
| [Conversion design system](skills/conversion-design-system/SKILL.md) | You are designing or critiquing a page, email, ad, post, navbar, OG image, or deck, including a brief that must land on a Figma canvas |
| [UI animate](skills/ui-animate/SKILL.md) | You are adding or reviewing UI motion and need a decision before a curve |
| [No-login lead hub](skills/no-login-lead-hub/SKILL.md) | You are building a public lesson hub with no account wall and an in-scope coach |
| [Cold-to-client funnel](skills/cold-to-client-funnel/SKILL.md) | You are turning attention into a cohort: challenge or webinar, trial, pitch audit, affiliates, operating manual |
| [Warm outbound, 8 desks](skills/warm-outbound-8-desks/SKILL.md) | You are running signal-based outreach across LinkedIn, then email, then WhatsApp |
| [YouTube to skill](skills/youtube-to-skill/SKILL.md) | You are turning a creator's videos into a cited skill and refusing to install it until it passes a real task |
| [KDP print publishing](skills/kdp-print-publishing/SKILL.md) | You are validating, designing, and uploading an original paperback or hardcover |
| [Safe folder organizer](skills/safe-folder-organizer/SKILL.md) | You are sorting a local folder by contents, with an undo log and no deletes |

## Prompt packs

| Pack | What is inside |
| --- | --- |
| [Powerhouse designer](prompts/powerhouse-designer.md) | Master system prompt, per-asset brief, critique and upgrade, Figma MCP Auto Layout brief |
| [Execution partner](prompts/execution-partner.md) | Standing partner mode, plus seven jobs: next business, AI version of yourself, digital product, software company, competitor intelligence, autonomous workflow, wealth roadmap |
| [Funnel and pitch](prompts/funnel-and-pitch.md) | Lead magnet hub builder, pitch transcript auditor, 5-day challenge architect, AI Employee manual |

## Playbooks

| Playbook | What is inside |
| --- | --- |
| [Design reference galleries](playbooks/design-reference-galleries.md) | The ten galleries, ui-skills.com, and Figma MCP write-to-canvas notes |
| [Web design and marketing pillars](playbooks/web-design-and-marketing-pillars.md) | Offer and copy, tokens, funnel architecture, paid testing, SEO/AEO and performance, retention and attribution |
| [Content factory conveyor](playbooks/content-factory-conveyor.md) | Eight stages from idea through schedule, using Whisper, FFmpeg, and Remotion |

## Conventions

- A skill tells the agent what to produce and when to stop. It does not invent proof, prices, testimonials, or file deletes.
- Motion rules in `ui-animate` follow Emil Kowalski's published decision order and link back to it. They are this repo's operating copy, not a mirror of his repository.
- KDP measurements cite Amazon's help pages. If Amazon's page and the skill disagree, Amazon's page wins.
- Prompt packs and skills stay in step. When a score band or a commission rate changes, change it in both places.
