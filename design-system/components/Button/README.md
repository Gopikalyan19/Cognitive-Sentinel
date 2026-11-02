# Button

Buttons start the one action a screen is about, or move between steps.

**Use** the primary button once per screen, top right of the page header, labelled with what happens next ("Trace the evidence"). Use the outline button for navigation in the top bar, always naming the destination ("Next: Evidence trail"). Use icon buttons for secondary controls (fullscreen, shortcuts, enlarge map), each with a tooltip and an `aria-label`.

**Anatomy:** 36px tall (44px large), 16px side padding, `body` text at weight 500–600, square corners (`radius-none`). Primary: `brand` fill, white text (13.75:1), `brand-600` on hover. Outline: white with a `line` border, `sunken` on hover. Disabled: 40–50% opacity, no pointer events.

**Don't** use `accent`, `warn` or `down` for buttons: those colours carry meaning.

Source: `src/components/ui/button.tsx`, top bar buttons in `src/ui/SentinelApp.tsx`.
