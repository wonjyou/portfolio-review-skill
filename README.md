# portfolio-review

A Claude Code skill that conducts comprehensive design portfolio reviews from a hiring manager perspective. Created by Won J. You.

## What it does

When triggered, this skill asks a few quick questions (your goal, the scope of the review, the output format, and whether you want annotated screenshots), then evaluates the portfolio and produces a structured annotated report with severity-coded issues and a prioritized action plan. Reports can be exported as a self-contained HTML file, and for live portfolio sites the major issues can be marked directly on screenshots of your pages.

## Triggers

The skill activates when someone:

- Shares a portfolio URL or PDF and asks for feedback, critique, or review
- Mentions seniority levels (junior, mid, senior, staff, lead, director) alongside a portfolio
- Says things like "roast my portfolio", "is my portfolio ready for [role]", or "what's wrong with my portfolio"

## Evaluation dimensions

| Dimension | What's assessed |
|---|---|
| **Copy & Writing** | Headlines, body copy, typos, grammar, witty/distinctive copy, micro-copy |
| **Information Architecture** | Work visibility, structure, navigation, responsiveness |
| **Positioning, Brand & Originality** | Market fit, positioning coherence, specialization, personality, creative distinctiveness |
| **Skills Demonstrated** | Evidenced vs. claimed competencies |
| **Case Studies** | Client/context/users/problem space foundations, process proportion, design clarity, rationale, live links/prototypes/demos, image legibility |
| **Call-to-Actions** | Contact discoverability, resume link, social profiles |
| **About Me & Essential Info** | Who/what/strengths/impact checklist, narrative, voice |
| **Visual Design Quality** | Gestalt principles, Dieter Rams principles, typography, color, spacing |
| **Portfolio Usability** | Scannability, wayfinding, labeling, cognitive load, performance, craft details and delight |
| **Positioning Coherence** | Whether the portfolio actually supports the target role |
| **Leadership Signal Evaluation** | Contribution vs. team outcomes, leadership vs. execution, cross-functional influence *(Lead+ only)* |

## Report structure

- **Executive Summary** with overall readiness score (X/10)
- **Issue Log** — all findings with severity codes (🔴 Critical / 🟡 Major / 🟢 Minor)
- **Section-by-Section Analysis** — detailed, referenced feedback per dimension
- **Level Assessment** — does the portfolio read at the target seniority level?
- **Priority Action Plan** — top 5 fixes in order of impact
- **What's Working** — genuine strengths to preserve
- **Hiring Manager Verdict** — candid debrief as if briefing a recruiter
- **Optional HTML export** — self-contained file with styled layout, color-coded severity, and checklist rendering
- **Optional annotated screenshots** — for URL portfolios, Claude opens each page in a headless browser (Playwright), marks the 🔴 Critical and 🟡 Major issues directly on the live page with numbered, severity-colored callouts that match the Issue Log, and embeds the figures in the report

## Example use cases

### Full portfolio review before a job search

> "I'm applying for senior product designer roles at mid-size startups. Here's my portfolio: https://yourname.com — can you do a full review?"

Claude opens with two clarifying questions, then delivers a scored report across all dimensions with severity-coded issues and a prioritized top-5 fix list.

---

### Readiness check for a specific company tier

> "Is my portfolio ready for a FAANG-level senior IC role? PDF attached."

Claude calibrates the review against Senior/Staff-level expectations — emphasizing systems thinking, measurable outcomes, and cross-functional influence signals — and gives a candid hiring-manager verdict.

---

### Single case study deep dive

> "I want feedback only on my checkout redesign case study: https://yourname.com/checkout. I'm targeting a lead role."

Claude scopes the review to that case study and evaluates problem framing, role clarity, process documentation, decision rationale, and outcome evidence at lead-level bar.

---

### First portfolio out of bootcamp

> "I just finished a UX bootcamp and built my first portfolio. Roast it: https://yourname.com"

Claude applies the junior-level rubric, flags the most common entry-level mistakes (assertion-without-evidence, missing context, weak CTAs), and outputs a prioritized action plan.

---

### Freelance / agency positioning

> "I do brand and web design for agencies. Here's my site: https://yourname.com — does it position me well for B2B agency clients?"

Claude evaluates positioning coherence, specialization clarity, and whether the work speaks to the right buyer — not just general design quality.

---

### Export report as HTML

> "Review my portfolio at https://yourname.com and export the report as an HTML file I can share with my mentor."

Claude runs the full review and writes a self-contained `.html` file with styled severity badges, a color-coded issue log, and checklist rendering.

---

### Show me where the problems are

> "Review https://yourname.com for mid-level product roles and include annotated screenshots of the biggest issues."

Claude opens each page in a headless browser and marks every 🔴 Critical and 🟡 Major issue right on the page: a colored box around the problem and a short numbered label that matches the Issue Log. Missing elements (a resume link, an outcomes section) get a dashed box where they should be. The figures are added to the report and saved as images in a `portfolio-review-[name]-screenshots/` folder.

---

### Targeted section fix

> "My About page feels weak. Can you review just that section? https://yourname.com/about"

Claude evaluates the About page against the who/what/strengths/impact checklist and narrative criteria, without scoring the rest of the portfolio.

---

## Installation

In Claude Code, add this repository as a plugin marketplace and install the plugin:

```
/plugin marketplace add wonjyou/portfolio-review-skill
/plugin install portfolio-review@portfolio-review-skill
```

On Claude Code 2.1.275 or later you can do it in one step:

```
/plugin install portfolio-review --marketplace wonjyou/portfolio-review-skill
```

Start a new session and the skill is ready. Share a portfolio link or PDF and ask for a review.

### Local development

To try changes from a local clone, add the folder as a marketplace instead:

```
/plugin marketplace add /path/to/portfolio-review-skill
/plugin install portfolio-review@portfolio-review-skill
```

### Requirements for annotated screenshots

Screenshots are optional and only work for live portfolio sites (not PDFs). They need:

- **Node.js 18 or later**
- **Internet access** to download [Playwright](https://playwright.dev) and its Chromium browser. Claude installs these into a temporary folder the first time you ask for screenshots.

Pages behind a password, a login, or bot protection can't be captured. Claude skips them, keeps the written feedback, and tells you which pages were skipped.

## Repository structure

```
portfolio-review-skill/
├── .claude-plugin/
│   ├── marketplace.json          # Plugin marketplace manifest
│   └── plugin.json               # Plugin metadata; loads the skill from the repo root
├── example/                      # Sample review report (PDF)
├── CLAUDE.md                     # Guidance for Claude Code when editing the skill
├── README.md                     # This file
└── SKILL.md                      # The skill definition
```
