# create-design-md

`create-design-md` is a Codex/Claude-style skill for creating or updating a frontend project's `DESIGN.md` file from the project's real CSS, Tailwind configuration, and UI components.

It is intended for repositories where AI coding agents need a reliable design reference before changing pages, styles, or components.

## What It Does

- Finds the target frontend project and its existing design sources.
- Reads CSS variables, Tailwind theme values, Tailwind v4 `@theme` tokens, and shared UI components.
- Extracts practical design tokens for colors, typography, spacing, radius, and reusable component styles.
- Produces a `DESIGN.md` file compatible with the `google-labs-code/design.md` convention.
- Validates the output with `npx @google/design.md lint DESIGN.md` when available, or falls back to local structural checks.
- Checks existing `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md` files and, with user approval, adds a short instruction that UI work should follow `DESIGN.md`.

## When To Use It

Use this skill when you want to:

- create a new `DESIGN.md` for a frontend project;
- update an existing `DESIGN.md` after UI or theme changes;
- document a design system from CSS/Tailwind/React code;
- help future AI agents follow the existing product style;
- capture colors, typography, spacing, radius, and component visual states as reusable design tokens.

## Installation

Copy this folder into your local skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R create-design-md ~/.codex/skills/create-design-md
```

Depending on your agent runtime, the skills directory may differ. The important file is:

```text
create-design-md/SKILL.md
```

## Usage Examples

```text
Create a DESIGN.md for example-project by reading Tailwind config, global CSS, and main React components.
```

```text
Update the existing DESIGN.md in this frontend project. Preserve accurate prose, refresh tokens from CSS variables and shared components, then validate the format.
```

```text
Generate DESIGN.md for this Vite React app. After validation, check AGENTS.md, CLAUDE.md, and GEMINI.md. Ask before adding any instruction that UI design should follow DESIGN.md.
```

## Output

The skill writes or updates:

```text
<frontend-project>/DESIGN.md
```

The generated document uses YAML frontmatter for machine-readable tokens and Markdown sections for human-readable usage guidance.

## Validation

The preferred validation command is:

```bash
npx @google/design.md lint DESIGN.md
```

If the official linter cannot run, the skill performs local structural checks for frontmatter, required token groups, duplicate headings, broken token references, component property names, CSS color values, and dimension units.

## Repository Contents

```text
create-design-md/
├── SKILL.md
├── README.md
└── LICENSE
```

## License

MIT License. See [LICENSE](LICENSE).
