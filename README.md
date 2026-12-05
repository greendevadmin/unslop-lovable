# unslop for Lovable

A skill for [Lovable](https://lovable.dev) that takes the "made by AI" look off a screen. It finds the tells of a vibecoded interface, like purple gradients, glows, emojis used as icons, shouty copy and uneven spacing. Then it sets a direction from your product and fixes the screen pass by pass, like a designer doing a redline review.

It changes the visuals only. Features, routes, data and integrations stay as they are.

## Install

In Lovable, open **Workspace settings → Skills → Add → Import from GitHub** and paste:

```
https://github.com/YOUR-USERNAME/unslop-lovable/tree/main/skills/unslop
```

The URL has to point to the `skills/unslop` folder, which contains `SKILL.md`.

You can also install from a file: download the `skills/unslop` folder as a ZIP and use **Add → Upload ZIP**. If you are not a workspace admin, add it as a personal skill under **Account settings → Skills**.

## Use

In a project chat, type `/unslop` with what you want:

```
/unslop this dashboard
/unslop the hero of the landing page
/unslop the login screen and make it feel like a real product
```

Or ask in your own words, like "take the AI look off this page". Lovable loads the skill by itself when the request matches it.

Before it edits anything, the skill shows its audit and the direction it proposes, and waits for your answer. If the screen is already good, it says so and suggests a few small refinements instead.

## What it does

- **Audit.** Lists every sign of slop and where it lives.
- **Direction.** Sets the character, the world of the product, the moments that carry the color and one signature detail, all taken from your product.
- **Nine passes, in order.** Spacing, color, icons, copy, type, layout, details, visuals and motion.
- **Project tokens.** Applies the look in `index.css` and `tailwind.config.ts` and fixes shadcn/ui components once, instead of patching every use.
- **Visuals.** Shows your product instead of a glossy 3D blob. When a hero needs a scene, it writes the prompt and uses an image generation tool if one is available.
- **Languages.** Has its own rules for Brazilian Portuguese, Arabic, Hebrew, Persian, Urdu, Korean, Japanese and Chinese.

## What is in this repository

```
skills/unslop/
├── SKILL.md                    main workflow and the nine passes
├── LICENSE                     CC BY 4.0 license text
└── references/
    ├── lovable-stack.md        tokens, shadcn/ui, images and what not to touch
    ├── signs.md                signs of slop and the fix for each
    ├── tokens.md               starting values for spacing, color, type and motion
    ├── visuals.md              how to choose and generate the right visual
    ├── effects.md              code effects, in TypeScript and React
    ├── refs.md                 description of the reference screens
    ├── pt-br.md                rules for Brazilian Portuguese
    ├── rtl.md                  Arabic, Hebrew, Persian and Urdu
    └── cjk.md                  Korean, Japanese and Chinese
```

## Not in this version

The original unslop can also render a short video of the screen unslopping itself, and snapshot a live site with a script. Both need Playwright and ffmpeg running locally, which a Lovable project does not have. To use the video, use the [original project](https://github.com/heydamir/unslop) in Claude Code or Codex.

## Credits

This skill is based on **[unslop](https://github.com/heydamir/unslop)**, created by **Damir Sokolovsky** ([@heydamir](https://x.com/heydamir)), who started the Unslopping series on X. The author's site: [heydamir.design/unslop](https://heydamir.design/unslop).

The workflow, the audit and the nine passes are the original's. This is an adaptation for Lovable. It is not the official project and it is not endorsed by the author.

### What was changed

- Added a Lovable stack reference, covering tokens, shadcn/ui and images.
- Added a scope rule: visual changes only, without touching logic, data or locked files.
- Added a reference for Brazilian Portuguese.
- Rewrote the effects code in TypeScript and React.
- Adjusted the image generation flow, so the prompt is approved together with the direction.
- Removed the story video, the snapshot scripts, the tests and the reference images.

## License

This material is distributed under the [CC BY 4.0](LICENSE) license. You may use, change and share it, including commercially, as long as you credit Damir Sokolovsky, link to the [original repository](https://github.com/heydamir/unslop), and indicate if you made changes.
