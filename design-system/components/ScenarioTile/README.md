# ScenarioTile

Scenario tiles let a visitor pick one of the four scenarios on the Mission brief.

**Anatomy:** a white tile with a 1px `line` border; a 44px `accent-50` square holding the scenario icon in `accent`; "SCENARIO B" in `eyebrow` `subtle`, "Main story" in `accent` on the lead scenario; the name in `body` 16/600; a one-line tagline in `caption`. Selected: an `accent` border at 50%, a 3px `accent` underline and a check icon; others show a chevron that nudges right on hover.

**Behaviour:** the tiles form a radio group; keys A–D pick a scenario from anywhere.

Source: `Brief` in `src/ui/screens.tsx`.
