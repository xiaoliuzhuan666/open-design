# Asset Workflow

Use this workflow for every new page or visual revision.

## 1. Inventory The Reference

List elements by layer:

```text
background plate:
  sky gradient, cloud sea, rainbow, star field, star chains, glow

decoration assets:
  smiling cloud, loose stars, character, star IP, treasure chest, family figures

reward backings:
  empty glowing star bases, halos, pedestals

reward objects:
  camera, robot, gift, planet, book, toy, custom prize

real components:
  title, subtitle, balance, tabs, lists, cards, prices, buttons, inputs, states
```

## 2. Decide Reuse First

Before generating anything, check whether the page already has reusable:

- Background plate.
- Coin icon.
- Star IP.
- Cloud/rainbow assets.
- Reward objects.
- Star backings.
- Task icons.
- Modal decorations.

Only generate missing or unsuitable assets.

## 3. Generate Clean Background Plates

Background plates are full-page atmospheric images. They should contain no UI.

Keep:

- Sky gradient.
- Clouds.
- Rainbow when the reference uses it.
- Star particles.
- Star chains / constellation lines.
- Lower cloud sea and distant glow.

Remove:

- Titles and subtitles.
- Cards and panels.
- Buttons and tabs.
- Coin numbers and prices.
- Characters and star IP.
- Reward objects.
- Any readable text.

Recommended names:

```text
assets/<page>/bg-plate.png
assets/<page>/bg-deep-space.png
assets/<page>/deco-rainbow.png
assets/<page>/deco-cloud-smile.png
```

## 4. Separate Reward Layers

For reward pages, generate or crop these independently:

```text
reward-backing: glowing star backing, empty center
reward-object: camera, robot, gift, planet, etc.
reward-ui: price, status, selection, confirm button
```

Wrong:

```text
camera baked into yellow star
robot baked into purple star
price label baked into reward image
```

Right:

```text
reward-star-gold.png
reward-camera.png
real DOM price pill: 200 星币
```

## 5. Compose As A Real Page

Render the background image at the bottom. Place decorative assets above it. Build the user-facing UI as components.

Important:

- Tap targets at least 44px.
- Long Chinese text should not be clipped.
- Star IP should support the story, not hide content.
- Lists, tabs, modals, and buttons should be interactive in previews.
- Keep page dimensions realistic for mobile preview, usually 390-430px wide and 844-932px tall.

## 6. Move To Production Code

When implementing in a project:

- Convert the preview into the target framework.
- Keep image assets under that project's static asset structure.
- Keep data arrays and states in JavaScript/TypeScript/Vue state, not in images.
- Preserve page-specific business logic.
- Do not touch unrelated pages.

