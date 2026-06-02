# Star Coin Theme

This is the shared visual system for family-growth star-coin pages.

## Visual Direction

Use a cheerful 3D candy-like mini program style:

- Dreamy sky gradients: cyan, sky blue, lavender, pink-purple.
- Starry depth: deep blue/purple reward sections, star fields, star chains, soft halos.
- Soft 3D shapes: gummy stars, rounded clouds, glossy coins, toy-like reward objects.
- Glass UI: white translucent cards, thick white borders, inner highlights, purple glow shadows.
- Friendly IP: star character / star IP as a recurring companion, never blocking core text.

Avoid flat gray admin styling. These pages should feel like a child-facing reward world while keeping controls readable and tappable.

## Palette Roles

Use these roles instead of copying exact hex values blindly:

- Sky base: cyan to sky blue for normal page background.
- Dream glow: lavender and pink-purple for atmospheric depth.
- Star coin: warm yellow and orange for primary coin value, primary CTA, and important rewards.
- Task purple: vivid purple/lilac for add-task actions and task accents.
- Growth mint: mint/green for growth, completion, and positive state.
- Record blue: clean blue for history and informational states.
- Reward coral: coral/pink for exchange, selected, and warm emotional accents.
- Deep-space reward: navy, royal blue, violet, and scattered glow for reward sky areas.

## Glass Card Rules

Glass cards should look like project popups:

- White or near-white translucent fill.
- Thick white border.
- Inner top-left highlight or soft gloss.
- Purple/lavender outer shadow.
- Rounded corners large enough to feel soft, but not so large that content looks like pills.
- Content must remain readable over background art.

Use one unified glass surface for dense home screens when separate cards create visual fragmentation. Use smaller glass cards for repeated items, dialogs, and compact stats.

## Typography

- Large hero titles can use gradient fill, white stroke, and soft shadow.
- Subtitle pills can use white translucent glass with lavender glow.
- Page text stays real DOM/WXML/Vue text.
- Do not bake readable copy into generated background art.
- Keep numbers and labels clear enough for children and parents.

## Recurring Components

- Star coin balance: gold coin icon + large number + short label.
- Task list: colorful rounded task items with icon, name, frequency/state, and coin reward.
- Reward sky: glowing star backings with separate reward objects placed above.
- Add buttons: visually distinct by purpose. Add task can use warm gold/orange; add reward can use purple/lilac.
- Modal: thick glass container, friendly icon header, gold primary button.

## Do Not

- Do not paste a complete screenshot as the final page.
- Do not place text, prices, buttons, tabs, or form values inside generated images.
- Do not combine reward objects with their star backing.
- Do not cover task text with star IP or character art.
- Do not let background opacity or white fog erase useful cloud, coin, and star details.

