---
name: wechat-miniapp-page
description: |
  Design and assemble star-coin family-growth mini program pages with the established dreamy 3D starry-sky, glass card, rainbow cloud, and star IP style. Use this skill whenever the user asks for new or revised pages for 星币, 奖励星空, 星币任务, 钱包/小金库, 孩子档案, 家庭组, task modals, reward pages, or any family-growth mini program / uni-app / WeChat page that should match the previous visual system.
triggers:
  - "星币页面"
  - "奖励星空"
  - "星币任务"
  - "星币小金库"
  - "孩子档案"
  - "家庭成长小程序"
  - "小程序页面"
  - "wechat miniapp page"
  - "3D 梦幻星空"
  - "玻璃卡"
  - "彩虹云朵"
  - "星星 IP"
od:
  mode: utility
  category: design-systems
---

# WeChat Mini Program Page

Use this skill to keep new family-growth / star-coin pages visually consistent with the earlier Open Design prototypes.

## Read Order

Read only the files needed for the task:

1. Always read `references/star-coin-theme.md`.
2. Always read `references/asset-workflow.md` before generating or composing visual assets.
3. Read `references/prompts.md` when image generation or asset editing is needed.
4. Read `references/page-flow.md` when building a full page, popup, or uni-app implementation.
5. Read `references/checklist.md` before reporting completion.

## Core Rule

Build pages from layers:

```text
background plate + independent decoration PNG assets + real UI components
```

Keep page data and readable text out of generated images. Titles, subtitles, cards, buttons, tabs, prices, coin numbers, status labels, inputs, sliders, and click behavior should be DOM/WXML/Vue components. Use image assets for atmosphere, characters, reward objects, star backings, clouds, rainbow, treasure chest, and other illustration layers.

## When A Reference Image Is Provided

1. Identify the page type: home, wallet, reward sky, task modal, child profile, family group, task management, or another feature page.
2. Make an element inventory:
   - Background plate: sky, clouds, glow, star field, star chains, lower cloud sea.
   - Decoration assets: rainbow, smiling cloud, loose stars, sparkles, character groups, star IP, treasure chest.
   - Reward assets: object layer and backing layer separated.
   - Real components: all text, values, cards, lists, tabs, form controls, buttons, states, and interactions.
3. Generate or reuse only the missing assets.
4. Compose a preview page first when the target implementation is unclear.
5. Move to uni-app / WeChat / project code only after the preview structure and visual direction are accepted or clearly specified.

## Page Families

- Home: dreamy sky background, one unified glass surface, current coin balance, star-coin task list, reward sky section, bottom navigation when needed.
- Wallet: 9:16 clean sky/cloud/rainbow background plate, top hero title/subtitle as real text, coin balance card, record tabs, record list.
- Reward sky: deep-space reward area with star chains, independent reward objects, independent glowing star backings, selectable reward cards, confirm action, insufficient-balance state.
- Task modal: glass modal, task name input, reward coin selector/slider, task type icons, save button, star IP decoration.
- Child profile: background plate, family/child character assets, star IP holding a card, avatar cards, add-child interaction.

## Output Expectations

For Open Design preview work, create a runnable HTML file under the skill or project artifact area and a screenshot for visual QA. For production app work, implement in the target framework while preserving the same asset/component split.

When reporting completion, state:

- Which page or component was updated.
- Which assets were generated, reused, or intentionally left as placeholders.
- Which text and data remain real components.
- What was verified, and what was not verified.

