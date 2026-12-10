# Designing and writing the report page

How to make a Neurons report page look chosen rather than generated, and read like a report someone decides from. It applies to every HTML page, artifact (HTML or React) and HTML deck; a doc follows the writing rules only.

Adapted from Anthropic's `frontend-design` skill (github.com/anthropics/skills) and the `report-builder` and `performance-report` skills (github.com/anthropics/knowledge-work-plugins), under the Apache License 2.0. `NOTICE.md` in this guide has the attribution and the licence. Changed for Neurons reports: the brand, structure and card visuals come from this guide, so only the choices those leave open are covered here.

## What is already decided, and what is yours

SKILL.md fixes the order of the sections, the finding cards and the card visuals (`report-visuals.md`), and the chosen style fixes the colours, fonts and logo. Never trade any of those for a design idea. What is left to you, and worth deciding on purpose for each report:

- **The opening.** A short lead above section 1: the report's title and the summary's top claim, in the words the summary uses. It repeats a finding; it never moves a section or a visual (the NIS gauge stays where `report-visuals.md` puts it). Make the title say what was found, not what was analysed.
- **Hierarchy.** One type scale, set on purpose: a few sizes with clear steps, weights that mean something, body lines under about 80 characters. One family, or two that are clearly different.
- **Layout.** Where the images sit against the words, how the side-by-side view breaks on a narrow screen, how much room the heatmaps get. Heatmaps are the evidence: give them space, never shrink them to decoration.
- **The one memorable thing.** Spend boldness in one place (often the opening finding) and keep everything around it quiet. Before handing over, remove one decoration.

Before you write the page, plan it in a few lines (the palette from the chosen style as named hex values, the type scale, a one-line layout idea per section) and check the plan against this report: if it would look the same for any report, change the part that would.

## Tells of a generated page

Avoid these unless the chosen style asks for them; they appear whatever the subject:

- Every section chopped into identical rounded cards with the same grey shadow. Finding cards are cards; the rest of the page needn't be.
- An ALL-CAPS tracked label above every heading, numbered markers (01, 02, 03) on content that isn't a sequence, and one word of a headline in another colour or italic.
- Bylines and date lines joined with middle dots, arrows appended to links, a monospace face for small labels, gradient washes as decoration. The captions and labels this guide specifies ("0:07.7 · frame 185", "name · type", "7.4 · Outstanding") keep their middle dots.
- Fade-and-slide entrances on every section and hover effects on every card. One deliberate moment at most; motion that answers a click (opening a card, switching a view) is fine.

Borders, numbering and dividers carry information: use them where they say something (the ranking is a sequence, so the ranked strip is numbered; the findings are not).

## Quality floor

Build to it without announcing it: the page works down to a phone's width, keyboard focus is visible, `prefers-reduced-motion` turns motion off, text meets contrast on its background in light and dark, and every visual says its values in text (`report-visuals.md`). When the host lets you look at what you built (a screenshot or a preview), look before you hand it over, and fix overlapping labels, clipped images and overflow.

## Writing the report

- **Numbers lead, words follow.** Not "strong attention on the product" but "Product attention 7.9, above its range of 5.1–6.8".
- **Every number carries its comparison:** its benchmark range or guideline, the other asset, or the group mean. A number with no baseline is a missed finding.
- **Name the outlier.** "Ad C is the only one below range on Brand Attention" says more than "results were mixed".
- **The summary is the product.** It is what SKILL.md section 2 says, and nothing more: the findings sections below hold the rest. Lead with what to decide, not with a table.
- **Never invent a number.** When a tool returned nothing for an asset or metric, write "not available" and say which, rather than leave the row out: a row that vanishes reads as broken data, a row that says "not available" is information.
- **Write for the reader.** Name things as the person knows them (the ad's name, "the logo"), not as the tools do (ids, view names). Plain verbs, sentence case, no filler; each piece of text does one job. A control says what it does ("Show fog map"), and the same action keeps the same name everywhere on the page.
