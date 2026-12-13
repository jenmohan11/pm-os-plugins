---
name: house-design-system
description: >
  Use whenever designing, building or restyling any screen, page, prototype,
  app, component, dashboard, deck or document for our products — so everything
  shares one look and feel: fonts, colours, tone, spacing and standard
  components (buttons, dropdowns, forms, cards, tables, status pills, empty
  states). Do NOT use for research, writing unrelated to a product, or
  non-visual coding.
---

# House design system

Everything we build should look like it came from the same team. This skill
holds our shared look and feel. It was taken from Launch Pad
(jenmohan11/prototype-launchpad-hub), which is the reference product.

## The rules, in short

1. **Use our colours and fonts only.** Never invent colours or pick other fonts.
2. **Reuse, don't redraw.** Use the project's existing shared components
   (e.g. `src/components/ui/`) before writing new ones.
3. **Light and dark.** Every screen must work in both.
4. **Plain words.** Write for business stakeholders, not engineers.
5. **Show before saving.** Show a screenshot of visual changes before
   committing them.

## Setting up a project

- **Lovable / Tailwind / shadcn projects:** copy `theme.css` (next to this
  file) over the project's `src/styles.css`, and load the fonts link below in
  the page head. Then use the theme names (`bg-primary`, `text-muted-foreground`,
  `border-border`, …) — never raw colour values.
- **Plain HTML pages:** define the hex values below as CSS variables in
  `:root` (and a dark version), and refer to them with `var(--name)`.
- Add this line to the project's `AGENTS.md`:
  > Look and feel: follow the `house-design-system` skill. Never hard-code
  > colours or fonts.

Fonts link:
`https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@600;700&family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans:wght@400;500;600&display=swap`

## Fonts

| Use | Font | Weight |
|---|---|---|
| Headings (h1–h3) | Bricolage Grotesque | 600–700, letter-spacing −0.01em |
| Body text, buttons, inputs | IBM Plex Sans | 400 body, 500 buttons, 600 labels |
| Small labels, IDs, table headers, status pills | IBM Plex Mono | 400–500 |

Sizes: body 14px, line height 1.5. h2 18px, h3 15px. Small labels 11–12px.

## Colours

| Role | Name in theme.css | Light | Dark |
|---|---|---|---|
| Page background | `background` | #EEF1F4 | #0D1319 |
| Cards, panels | `card` | #FFFFFF | #151D25 |
| Subtle fill | `secondary` / `muted` | #F5F7F9 | #1B252F |
| Main text | `foreground` | #12202C | #E5EBF0 |
| Secondary text | `muted-foreground` | #586775 | #93A2B0 |
| Lines, borders | `border` | #D3DAE1 | #28343F |
| Main action, links, focus | `primary` | #1F4FD8 | #7C9DFF |
| Highlight background | `accent` | #E3EAFB | #1D2A4A |
| Success | `success` / `success-soft` | #18763F / #DFF2E7 | #63D08F / #173022 |
| Warning | `warning` / `warning-soft` | #8F5A00 / #FAEFD9 | #F0B759 / #352A14 |
| Error, blocker | `destructive` / `destructive-soft` | #B42626 / #FBE8E8 | #FF8B8B / #3A1F22 |

Use colour for meaning, not decoration: blue = act here, green = done/OK,
amber = needs attention, red = blocked/error. Grey for everything else.

## Shape and spacing

- Cards and panels: white (`card`) on the grey page, 1px border, **10px**
  corners, 16px padding.
- Buttons, inputs, dropdowns: **7px** corners.
- Pills: fully rounded. Chips: 6px corners.
- Keep layouts on a 4px grid (4, 8, 12, 16, 24…). Gaps between panels: 16px.
- Page content max width about 1240px, centred.

## Components

**Buttons**
- Default: card background, 1px border, 7px corners, padding 7×12px,
  13px text, weight 500. Hover: border darkens to secondary-text grey.
- Primary (one per area at most): `primary` background, white text.
- Success / warning / error variants use those colours; warning and error
  buttons are outlined (coloured text and border), not filled.
- Small: padding 4×9px, 12px text.
- Disabled: 45% opacity, not-allowed cursor. Say why it's disabled nearby.
- Labels are verbs in sentence case: "Add requirement", not "Submit" or "ADD".

**Dropdowns (select menus)**
- Same look as text inputs: card background, 1px border, 7px corners,
  padding 7×9px, full width of their column.
- Always have a visible label above (12px, weight 600) — never only a
  placeholder.
- Options in sentence case, in a sensible order (most common first, or
  alphabetical). No more than one level of nesting.
- More than 8 options → use a searchable dropdown (combobox / command menu).
- 2–4 options that people switch between often → use chips or a toggle
  group instead of a dropdown.
- In React projects use the shared `Select` / `Command` components, not a
  hand-made menu.

**Text inputs and forms**
- Label above every field (12px, weight 600, 4px gap).
- Inputs: same style as dropdowns. Text areas at least 72px tall, resize
  vertically only.
- Focus: 2px `primary` outline with 2px offset, on every interactive element.
- Errors appear under the field in the error colour, in plain words saying
  how to fix it ("Add a link that starts with https://").

**Cards / panels**
- White card on the grey page, 10px corners, 1px border, 16px padding.
- Optional small label above the title: IBM Plex Mono, 11px, uppercase,
  letter-spacing 0.08em, secondary-text grey.

**Status pills**
- IBM Plex Mono 11px, fully rounded, padding 2×9px, with a 7px dot before
  the text.
- Coloured by meaning using the soft background + strong text pair:
  blocker = error colours, milestone/done = success, needs feedback = warning,
  change = accent/primary, plain comment = grey.

**Filter chips**
- 12px text, 6px corners, subtle fill, grey text. Selected: accent
  background, primary text, weight 600.

**Tables**
- Full width, 12.5px text, 6×8px cell padding, 1px line under each row.
- Header row: IBM Plex Mono 11px, uppercase, secondary-text grey.

**Messages (toasts) and empty states**
- Toasts: one short sentence about what happened and, if needed, what to do.
- Empty states: say what will appear here and how to add the first item —
  never just "No data".

## Tone of voice

- Plain-spoken, friendly, short sentences. No jargon or internal codes in the
  interface.
- Sentence case everywhere (titles, buttons, labels), not Title Case.
- Name things the way stakeholders do ("Requirements doc", not "ReqDoc").
- Say what happened and what to do next.

## Checklist before showing a screen

- [ ] Only theme colours and our three fonts
- [ ] Works in light and dark
- [ ] Every field and dropdown has a visible label
- [ ] One primary button per area at most
- [ ] Visible focus outline on everything clickable
- [ ] Wording is plain, sentence case, and tells people what to do
