# FeatureDotPlot

The feature dot-plot compares what the AI saw with the typical A and B profiles.

**Anatomy:** one row per feature: the name and observed value above a 6px `track` bar filled to the observed value in `neutral`; a `chart-a` circle marks typical A and a `chart-b` diamond marks typical B, both with a 2px white ring. A legend sits top right; one summary line below ("Closer to typical B on 3 of 4 features"). The scale is fixed at 0–1.2 so scenarios compare.

**Accessibility:** shape as well as colour separates A and B; a hidden table carries every value for screen readers; hovering a row shows the exact values.

Source: `src/ui/FeatureBars.tsx`.
