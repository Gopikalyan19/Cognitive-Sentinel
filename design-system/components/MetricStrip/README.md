# MetricStrip

The metric strip shows four headline numbers as one joined row.

**Anatomy:** four tiles separated by 1px of `line` (no gaps, one outer border). Each tile: a label in `body` 14/500, an optional ⓘ tooltip, the value in `kpi` with tabular figures, and a `caption` sub-line. A tile that needs attention gets a `warn-500` dot after its label, a `warn-25` background and its value in `warn`.

**Deltas** lead the sub-line: "−81 pts since T3" in `down`, "+3 pts" in `up`, "±0 pts" in `subtle`.

**Responsive:** 4 across from 1280px, 2 × 2 from 640px, stacked below.

Source: `Metric` in `src/ui/components.tsx`, strips in `Baseline` and `Change`.
