# Panel

A panel is the card that holds one view: a map, a chart, a list.

**Anatomy:** white, 1px `line` border, `shadow-card`, square, 20px padding (16px on phones). A header row holds a 28px tinted icon square (`brand-50` / `brand`, or `warn-50` / `warn` when the panel explains a problem), the title in `heading`, and an optional control at the right (e.g. the enlarge button). Content below stretches to the card's height, so a map can fill a tall card.

**Don't** nest panels or give inner blocks their own shadow; use a hairline `line` divider instead.

Source: `Panel` in `src/ui/components.tsx`.
