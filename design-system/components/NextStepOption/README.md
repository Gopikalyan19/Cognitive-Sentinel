# NextStepOption

Next-step options let a person pick the evidence-gathering action the Sentinel scored.

**Anatomy:** a vertical list of full-width rows, 1px `line` border, square. Each row: an icon, the option name in `body` 500, a one-line description in `caption`, and "risk ≈ N%" at the right. The recommended option gets a `brand-50` fill, a `brand` border at 50% and a "Recommended" label in `brand`. An option blocked by a safety rule is disabled at 45% opacity and says why.

**Behaviour:** rows are toggle buttons (`aria-pressed`). Choosing "Independent check" runs it live; the note under the list explains the selected option or the live result.

Source: `Decision` in `src/ui/screens.tsx`.
