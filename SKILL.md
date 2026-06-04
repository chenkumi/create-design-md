---
name: create-design-md
description: Use this skill when the user asks to create, update, or maintain a DESIGN.md file for a frontend project. Also use it when the user mentions generating design.md, documenting a design system, extracting design parameters from CSS/Tailwind/React components, helping future AI agents follow the existing UI style, or turning the current project's colors, typography, spacing, radius, and component visual conventions into documentation.
---

# Create DESIGN.md

Use this skill to create a `DESIGN.md` file for a frontend project so future coding agents can understand the project's existing visual language instead of guessing colors, typography, spacing, and component styles.

The `DESIGN.md` format follows `google-labs-code/design.md`: YAML frontmatter contains machine-readable design tokens, and the Markdown body contains human-readable design rationale. Tokens should be concrete values; prose should explain when and why to use them.

## Confirm First

1. Confirm the target frontend project path. If the user does not specify one, infer it from the current working directory, open files, or common monorepo folder names. Ask only when the inference is unreliable.
2. Confirm the output path. By default, write `DESIGN.md` to the target project root.
3. If the target already has `DESIGN.md`, read it first and treat the task as an update. Preserve still-accurate human-written design context instead of blindly replacing the file.

## Explore The Project

Use fast search tools first. Do not start by reading every file in the project.

1. Read project configuration:
   - `package.json`
   - `tailwind.config.*`
   - `vite.config.*`, `next.config.*`, or other framework config
   - `components.json`, design-system config, or UI library config
2. Read style sources:
   - `src/index.css`, `src/App.css`, `src/styles/**`
   - Tailwind v4 `@theme`, CSS custom properties, `:root`
   - theme providers, class variance authority definitions, button/card/input variants
3. Read representative UI:
   - app shell, layout, navigation, sidebar, header
   - common page components such as dashboards, login pages, forms, tables, chatrooms, reservation flows
   - shared components such as `Button`, `Card`, `Input`, `Dialog`, `Tabs`, `Badge`
4. Exclude build artifacts:
   - Do not analyze `dist`, `build`, `.next`, `node_modules`, coverage output, or generated files.

## Extract Design Parameters

Derive tokens from actual CSS and component usage. If configuration values conflict with component usage, prefer values that appear frequently in real UI and note the conflict in the Markdown body.

### Colors

Extract:
- CSS variables such as `--background`, `--foreground`, `--primary`
- Tailwind theme colors and Tailwind v4 `@theme --color-*`
- common classes such as `bg-*`, `text-*`, `border-*`, `ring-*`
- interaction states such as hover, active, focus, destructive, muted

Preferred names:
- `background`, `foreground`
- `primary`, `primary-foreground`
- `secondary`, `secondary-foreground`
- `accent`, `accent-foreground`
- `muted`, `muted-foreground`
- `border`, `input`, `ring`
- `destructive`, `destructive-foreground`

### Typography

Extract:
- `font-family`, Tailwind font families, external font loading
- heading, body, label, caption, and code sizes, weights, line heights, letter spacing
- class combinations such as `text-sm font-medium leading-none`

Create at least:
- `h1` or the highest-level project heading style
- `h2` or section heading style
- `body`
- `label`
- `caption` or `muted`

### Spacing And Radius

Extract:
- Tailwind spacing scale and CSS spacing variables
- layout gaps, padding, section spacing, form control height
- border radius scale, card/button/input radius

Suggested names:
- spacing: `xs`, `sm`, `md`, `lg`, `xl`
- radius: `sm`, `md`, `lg`, `full`

### Component Tokens

Create component tokens only for high-frequency, stable, reusable UI components. Do not put every one-off page style into `components`.

Prioritize:
- `button-primary`
- `button-secondary`
- `button-destructive`
- `input`
- `card`
- `nav-item`
- `dialog`
- `table`

Use common DESIGN.md component properties:
- `backgroundColor`
- `textColor`
- `typography`
- `rounded`
- `padding`
- `size`
- `height`
- `width`

## Output Format

`DESIGN.md` must use this structure. You may add project-specific sections, but do not duplicate headings.

```markdown
---
version: alpha
name: <Project or product name>
description: <Short design-system summary>
colors:
  primary: "<CSS color>"
typography:
  body:
    fontFamily: <font family>
    fontSize: <dimension>
rounded:
  md: <dimension>
spacing:
  md: <dimension or number>
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary-foreground}"
    rounded: "{rounded.md}"
---

# <Project name> Design System

## Overview

## Sources

## Colors

## Typography

## Spacing

## Components

## Usage Guidance
```

## Writing Principles

- Keep token values machine-readable. Colors should be valid CSS colors. Dimensions should include units such as `px` or `rem`.
- Use path syntax such as `{colors.primary}` for token references, and make sure every reference resolves.
- Use the Markdown body to explain how to apply the system, not merely to repeat YAML values.
- In `## Sources`, list the main evidence files, such as `src/index.css`, `tailwind.config.js`, and `src/components/ui/button.tsx`.
- If a design parameter does not have an explicit source, make a conservative inference and label it as inferred in prose.
- If the project uses shadcn/ui or Base UI, preserve its semantic token names instead of replacing them with brand terms that do not match existing classes.
- If the project uses Tailwind v4, prefer translating `@theme` and CSS variables into DESIGN.md tokens.

## Format Validation Finish

After creating or updating `DESIGN.md`, validate the format.

1. Prefer the official linter:

   ```bash
   npx @google/design.md lint DESIGN.md
   ```

2. If network access or package installation is unavailable, perform a local structural check:
   - The file starts and ends its YAML frontmatter with `---`.
   - The frontmatter includes at least `name`, and includes `colors` and `typography` when style data exists.
   - There are no duplicate Markdown section headings.
   - Component token references point to existing tokens.
   - Component properties are preferably limited to `backgroundColor`, `textColor`, `typography`, `rounded`, `padding`, `size`, `height`, `width`.
   - Color values are valid CSS color strings.
   - Dimension values include a valid CSS unit unless they are plain numbers.

3. If validation fails, fix `DESIGN.md` and validate again.
4. After validation passes, continue with "Agent Instruction File Sync".
5. In the final response, briefly list:
   - the `DESIGN.md` output path
   - the main source files analyzed
   - the validation method and result
   - the agent instruction file check/update result
   - any inferred values that need human confirmation

## Agent Instruction File Sync

After format validation passes, check whether the target project root contains any of these files:

- `AGENTS.md`
- `CLAUDE.md`
- `GEMINI.md`

For each existing file:

1. Read the file and determine whether it already contains an instruction that UI design should follow `DESIGN.md`. Accept semantically equivalent wording, for example:
   - UI/UX, frontend styling, or the design system must follow `DESIGN.md`
   - read `DESIGN.md` before modifying pages or components
   - visual tokens, colors, typography, spacing, or radius should follow `DESIGN.md`
2. If the file already contains an equivalent principle, do not add a duplicate. Report it as already present in the final response.
3. If the file exists but does not contain an equivalent principle, ask the user for approval first. Clearly list the files to update and the text you plan to add. Modify files only after the user agrees.
4. Keep the suggested text short and actionable. Place it in an existing UI, Frontend, Coding Rules, Project Rules, or similar section. If no suitable section exists, add a short section:

   ```markdown
   ## UI Design Guidelines
   - Before changing UI, styles, pages, or components, read and follow this project's `DESIGN.md`.
   - Colors, typography, spacing, radius, and component visual states should prioritize the design tokens and Usage Guidance in `DESIGN.md`.
   ```

5. If none of the files exist in the target project root, do not create them. Mention in the final response that no agent instruction files were found to sync.
6. After updating any file, read it again and verify the instruction appears only once and is placed reasonably.

## Common Commands

```bash
rg --files <project> | rg '(^|/)(tailwind\.config|package\.json|components\.json|src/.+\.(css|tsx|ts|jsx|js)$)'
rg '(@theme|:root|--color|--background|--primary|className=|cva\\(|variant)' <project>/src
npx @google/design.md lint <project>/DESIGN.md
rg -n 'DESIGN\\.md|design tokens|design system|UI design|style' <project>/AGENTS.md <project>/CLAUDE.md <project>/GEMINI.md
```
