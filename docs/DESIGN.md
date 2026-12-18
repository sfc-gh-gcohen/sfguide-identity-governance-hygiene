# Design Notes

## Visual identity

- **Palette:** charcoal and ink backgrounds, pale mineral surfaces, electric cyan data focus, amber for due work, red for critical/overdue work, green for complete or phishing-resistant posture.
- **Typography:** system sans for reliable offline rendering and system monospace for compact metadata and status labels. No remote font dependency; the landing page (`docs/index.html`) uses the same palette and type.
- **Layout:** a narrow review rail and spacious working canvas. The primary screen leads with one focal remediation number and a signal mix rather than a generic row of equal cards.
- **Interaction:** rows are real buttons or keyboard-focusable table rows. Proposal review uses a side drawer to keep the queue visible while evidence and action controls are open.
- **Responsive behavior:** below 950 px the top navigation and rail give way to a bottom tab bar with all four screens, KPI groups stack, wide queue content scrolls inside its own container, and the proposal drawer becomes full width on phones.
- **Motion:** page entrance and proposal drawer transitions are brief and disabled when `prefers-reduced-motion` is set.

## Trust cues

The header always shows Sample or Live. Sample mode labels the fixed synthetic date and the UI displays the generated evidence and confidence for each proposal. Live mode does not silently fall back to Sample when a Snowflake request fails.
