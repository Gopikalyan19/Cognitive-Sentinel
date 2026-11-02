# Cognitive Sentinel

A minimal, square, evidence-first interface for an AI trust demonstrator, built for a Tech Mahindra booth. One AI labels what a perimeter camera sees; Cognitive Sentinel checks whether the evidence behind that answer earns trust before a person relies on it. This system documents the tokens, type, layout and components of that web app (Next.js, React, Tailwind CSS).

The colour palette follows the Tech Mahindra logo guidelines (October 2025). The lozenge in Logos is the client's mark, used here with the client's permission.

## Content fundamentals

The UI speaks plainly, to a visitor standing a few metres away.

- **One idea per screen.** Each page title states its point as a sentence: "The Perception AI changes its answer", not "Change analysis".
- **Sentence case everywhere.** Buttons, labels, statuses and option names: "Decide on trust", "Not trusted", "Independent check". Uppercase only in the `eyebrow` style.
- **Numbers carry units and direction.** "97%", "−81 pts since T3", "risk ≈ 39%". Percentages are whole numbers.
- **Name the next thing.** Navigation says where it goes: "Next: Evidence trail", "Trace the evidence".
- **Every claim is traceable.** Evidence uses IDs in the `id` style (E-001…), explanations use H1–H3, times use T1–T4.
- **The human decides.** Copy never implies the system acts on its own: "Recommends", "Autonomous action: Not enabled".
- **Labels:** step tags read "Step 3 of 7 · T4"; the step name is already the top bar title, so it is not repeated.

## Visual foundations

### Colour

| Role | Tokens | Rule |
| --- | --- | --- |
| Primary | `brand`, `brand-600`, `brand-50` | The only button and selection colour. One primary button per screen. |
| Brand accent | `accent` | Logo and one or two small labels. Never a button, never an alert. |
| Text | `ink`, `body`, `subtle`, `muted` | Darkest to quietest. `muted` is the floor for text (4.7:1). |
| Surfaces | `canvas`, `sunken`, `track`, `banner` | White page; tints for hover rows, empty bars and the brief banner. |
| Lines | `line`, `line-strong` | Every border is 1px `line`; hover moves to `line-strong`. |
| Status | `up*`, `warn*`, `down*` | Meaning only: trusted / needs attention / not trusted. Always with words or an icon, never colour alone. |
| Data | `chart-a`, `chart-b`, `chart-consistency`, `teal-*` | Charts and hypothesis tags. Validated for colour-blind separation. |

Status colours are reserved. A step that merely draws attention uses `brand`; orange appears only when something actually moved or needs verifying.

### Type

Inter for everything, JetBrains Mono for IDs and times. Nine text styles in five sizes (12, 14, 16, 24 and 36px), from `caption` to `display`; nothing smaller than 12px. Numbers that change between scenarios use tabular figures so they don't shift. On screens 1920px and wider the root size grows from 16px to 17px, so every size scales by about 6% for viewing distance.

### Layout

- **Shell:** a 240px sidebar (`sidebar-width`), a 64px top bar (`topbar-height`) and a scrolling content column up to 1760px wide.
- **Gutters:** equal on all four sides: 16px phone, 24px tablet, 32px laptop and up (`space-4`, `space-6`, `space-8`).
- **Breakpoints:** sidebar docks at 1024px; two-column pages from 1440px; the evidence table appears from 1280px (stacked rows below).
- **Present mode** (key P) hides the sidebar on any screen; it opens as a drawer.

### Shape and elevation

Square. `radius-none` on every card, button, tag, tooltip and dialog; `radius-full` only for status dots, progress dots and the safety pill. Cards are white with a 1px `line` border and `shadow-card`; popovers use `shadow-popover`. No gradients except the faint fill under the trend chart's confidence line.

## Iconography

Lucide icons at 15–18px, 2px stroke, in `subtle` or the colour of the text they sit beside. An icon always pairs with a word; status icons (check, warning triangle) repeat the status text, never replace it. The perimeter map is a stylised aerial illustration with an invented layout: no real locations, layouts or object signatures.

## Accessibility

- Text meets 4.5:1 on its background in every documented pair (see each colour's usage note). Known exceptions: `chart-b` as a marker (2.6:1) is always a diamond with a legend; `blush` and `neutral` are never text.
- Every control has a visible focus ring (2px `brand` at 40%).
- Space and Enter press the focused control; presenter keys (→ ← 1–7 A–D I R F P ?) apply only when no control has focus.
- Charts never rely on colour alone: shapes differ, lines are labelled at their ends, and the feature chart carries a hidden data table.

## Behaviour

| Key | Action |
| --- | --- |
| → Space PageDown | Next step |
| ← PageUp | Previous step |
| 1–7 | Jump to a step |
| A–D | Pick a scenario |
| I | Run the independent check |
| R | Restart |
| F | Fullscreen |
| P | Present mode (hide the sidebar) |
| ? | Show shortcuts |

Motion is short and functional: page changes fade and rise 10px over 180ms; the current-step highlight slides between steps; nothing loops except the radar sweep and the object marker on the map.

## About the component previews

The previews in this system are static HTML renditions, hand-written from the React components in `src/ui/` and styled only with these tokens. They show the components' look and states; the live behaviour is in the app.

Not included yet: the Tech Mahindra brand typeface (Inter stands in until the font files are available), and a dark theme.
