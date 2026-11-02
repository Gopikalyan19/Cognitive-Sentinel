# TopBar

The top bar tells the presenter where they are and what comes next.

**Anatomy:** 64px tall, white, a `line` bottom border. Left: scenario and phase in `caption` `subtle`, the step name in `heading` 600. Right: the "Synthetic data · human decides" pill (2xl screens only), seven progress dots with "3/7", a back icon button, the outline "Next: ‹step›" button, then present-mode, shortcuts and fullscreen icon buttons.

**Progress dots:** passed steps `brand` at 45%, the current step a 24px `brand` bar, upcoming steps `track`. Each dot is a button that jumps to its step.

**Responsive:** on phones only ☰, the title and the arrows remain.

Source: `Shell` in `src/ui/SentinelApp.tsx`.
