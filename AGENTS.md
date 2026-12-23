# Project instructions

Graupl Navigation Shelf owns the navigation shelf component and its shelf-aware utilities.

Read and follow the [shared Graupl project instructions](https://github.com/Graupl/core/blob/1.x/AGENTS.md) before planning, implementing, or reviewing changes. Read `../core/AGENTS.md` when a sibling Graupl Core checkout is available, otherwise use the linked file. Those instructions also require reading Accessible Ecosystem Core's shared instructions.

Read the [contribution guidelines](.github/CONTRIBUTING.md), [AI contribution policy](.github/AI_CONTRIBUTIONS.md), and [accessibility policy](.github/ACCESSIBILITY.md). Use [Unslop](skills/unslop/SKILL.md) for documentation, comments, and explanations.

## Responsive behavior and focus

- Preserve the shelf's focus behavior when it opens or closes and when the layout changes. Check keyboard focus and visible focus separately, and verify breakpoint changes and Escape in a browser when those paths are affected.
