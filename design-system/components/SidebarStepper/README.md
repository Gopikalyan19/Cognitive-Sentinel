# SidebarStepper

The sidebar stepper lists the seven steps, grouped into three phases, with the scenario picker at the bottom.

**Anatomy:** 240px wide, white, a `line` right border. Logo and product name at the top. Phase labels in `caption` `muted`. Each step: a number (or a tick once passed) in `muted`, the name in `body`. The current step sits on a `brand-50` highlight in `brand` at weight 500; the highlight slides when the step changes. At the bottom, above a divider: the scenario picker (letter tag, name, chevron) and "Restart demo" with its R key hint.

**Behaviour:** below 1024px, and in present mode, the sidebar becomes a drawer opened from the ☰ button; Escape closes it.

Source: `Stepper`, `ScenarioSwitcher` and `Shell` in `src/ui/SentinelApp.tsx`.
