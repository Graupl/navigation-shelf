# Project instructions

Graupl Navigation Shelf is part of Graupl and Accessible Ecosystem.

Read the [contribution guidelines](.github/CONTRIBUTING.md), [AI contribution policy](.github/AI_CONTRIBUTIONS.md), and [accessibility policy](.github/ACCESSIBILITY.md). Use [Unslop](skills/unslop/SKILL.md) for documentation, comments, and explanations.

Follow [Accessible Ecosystem Core's project instructions](https://github.com/Accessible-Ecosystem/core/blob/1.x/AGENTS.md) where they apply. Have another agent independently review each change and resolve its findings before finishing.

Keep JavaScript source in `src/js/`. Keep Sass source in `src/scss/` and public entry points in `scss/`. Preserve the package exports and compiled file paths that consumers use. Run the checks in the contribution guidelines and verify the packed package when changing its build or exports.

## Documentation and examples

- Verify documented option names, defaults, and behavior against the version the docs load. When an example demonstrates keyboard handling, timing, or what happens at a boundary, change the option and exercise that behavior in a browser.
- Use consistent names and structure across related examples. Keep setup in each guide when that makes it easier to see which component the example creates, which options it passes, and how it disposes of the instance.

## Responsive behavior and focus

- Let the component that owns a responsive setting manage its media-query listener. Use Core's tracked listeners, timers, and animation frames so disposal cancels pending work.
- Preserve the shelf's focus behavior when it opens or closes and when the layout changes. Check keyboard focus and visible focus separately, and verify breakpoint changes and Escape in a browser when those paths are affected.
