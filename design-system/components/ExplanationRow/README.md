# ExplanationRow

An explanation row shows one competing explanation and how much the evidence supports it.

**Anatomy:** the hypothesis ID in `id` style in its colour (H1 `brand`, H2 `warn-500`, H3 `neutral`), "· Leading" on the top row, the explanation in `body` 16/600, the score in `kpi` in the same colour at the right, a 6px bar on `track`, the lead evidence in words, then the evidence IDs in `caption`.

**Order:** highest score first; each explanation keeps its colour wherever it lands. Rows sit in one card divided by `line`.

Source: `Hypotheses` in `src/ui/screens.tsx`.
