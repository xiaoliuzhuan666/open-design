# Page Flow

This is the end-to-end workflow for a new page.

## Step 1 - Confirm The Page Role

Name the page and its job:

- Home.
- Wallet / star coin records.
- Reward sky / exchange.
- Task modal.
- Child profile.
- Family group.
- Task management.
- Another feature page.

Do not start from decoration. Start from what the user needs to do on the page.

## Step 2 - Lock The Visual System

Use `star-coin-theme.md` as the baseline:

- Dreamy sky / deep-space reward world.
- White glass cards and modal surfaces.
- Star coin gold for primary value and CTA.
- Purple/lilac and mint accents.
- Star IP and soft 3D objects as supporting assets.

## Step 3 - Build The Layer Plan

Write a short layer plan before editing:

```text
background:
  bg-plate.png

decorations:
  star-ip.png, rainbow.png, cloud-smile.png

components:
  title, balance card, task list, reward grid, modal, buttons

interactions:
  select reward, confirm exchange, add task, switch child
```

## Step 4 - Generate Or Reuse Assets

Use `asset-workflow.md` and `prompts.md`.

Prefer existing assets when they match. Generate only what is missing.

## Step 5 - Compose Preview

For a prototype, create one HTML page with:

- Real text.
- Data arrays for list/card content.
- Working selection and button behavior.
- Mobile viewport constraints.
- Asset references that can be checked.

For project code, implement the same component structure in the target framework.

## Step 6 - Visual QA

Render a screenshot and check:

- Background is not blank.
- Text is not hidden by illustration.
- Star IP does not block task chips or buttons.
- Glass cards remain readable.
- Bottom buttons fit within viewport.
- Reward objects and star backings are separated.
- Long labels do not clip.
- Mobile tap targets are comfortable.

## Step 7 - Verification

For static preview work:

```bash
corepack pnpm guard
corepack pnpm typecheck
```

Also check that all referenced images exist.

For production app work, run the package-specific command from the target project. If full validation is not possible, state exactly what was checked.

## Step 8 - Report

Report in product terms:

- Page created or changed.
- Main visual behavior.
- Asset reuse/generation.
- Interactions available.
- Validation result.

Avoid listing every CSS property unless the user asks.

