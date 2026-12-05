# Working inside a Lovable project

How to apply the passes in a typical Lovable project: React, Vite, TypeScript, Tailwind and shadcn/ui. Projects differ, so look at the files before assuming any of this, and where the project already does something a different way, follow the project.

## Where things live

| What | Where |
| --- | --- |
| Colors, radius and fonts as variables | `src/index.css`, under `:root` and `.dark` |
| The mapping from those variables to Tailwind classes, font families, radius, keyframes | `tailwind.config.ts`. On Tailwind 4 this mapping can live in the CSS instead, so check which one the project uses |
| shadcn components and their variants | `src/components/ui/` |
| Pages and sections | `src/pages/`, `src/components/` |
| Icons | `lucide-react` |
| Charts | `recharts`, often through `src/components/ui/chart.tsx` |
| Images that the code imports | `src/assets/` |
| Favicon, social image, files served as they are | `public/` |
| Page title, meta, fonts, `lang` and `dir` | `index.html` |

## Work through the tokens

The fastest way to a consistent screen is to change the tokens once and let the components follow, instead of overriding colors on every element.

1. After the direction is confirmed, write the neutral ramp, the accent, the radius and the fonts into `src/index.css` and `tailwind.config.ts`, for light and dark if the project has both.
2. Then fix the components to use the semantic classes: `bg-background`, `bg-card`, `bg-secondary`, `text-foreground`, `text-muted-foreground`, `border-border`, `bg-primary text-primary-foreground`, `ring-ring`. Replace raw values like `bg-[#141415]`, `text-white`, `border-white/10` or `text-purple-400`.
3. If a color has a meaning the shadcn set does not cover, like a positive change, add a token for it (`--success`) and map it in the config, so it is named and not hardcoded.

### Which ramp role goes into which token

| Role in [tokens.md](tokens.md) | shadcn token |
| --- | --- |
| Page background | `--background` |
| Card | `--card`, `--popover` |
| Raised, like an active row or input | `--secondary`, `--accent`, `--muted` |
| Hairline | `--border`, `--input` |
| Primary text | `--foreground`, `--card-foreground` |
| Secondary and muted text and icons | `--muted-foreground` |
| Accent | `--primary` for the action, `--ring` for focus |
| Text on the accent | `--primary-foreground` |
| Negative | `--destructive` |
| Deepest surface, like a sidebar | the project's `--sidebar-*` tokens, when it has a sidebar |

- Write the values in the format the project already uses. The shadcn default is an HSL triplet without the function, like `--background: 0 0% 8%`, used as `hsl(var(--background))`. The tables in tokens.md are hex, so convert them. Keep that format for every token, do not mix hex into a triplet file.
- A hairline at 8% of the text color can be a token with alpha, like `--border: 0 0% 93% / 0.08`, which works inside `hsl(var(--border))`. If the project builds opacity from the token with Tailwind's slash syntax, use a precomputed solid on the surface instead.
- `--radius` sets the shadcn radius scale. Set it to the control radius from the tokens, 8 to 10px, and let cards and panels use the larger steps on purpose.

## Restyle components once, not per use

- A button, input, card, badge or tab that looks wrong everywhere gets fixed in its file in `src/components/ui/`, in the `cva` variants, so every use follows. Do not patch each use with extra classes.
- This is the one place where editing a shadcn file is right. Keep the component's API, variant names and props as they are, so nothing that uses them breaks.
- Remove glow, gradient and `shadow-*` extras from variants, set one press scale (`active:scale-[0.98]`), and name transitions (`transition-colors`).
- Pages that override a component's look with long class strings are a sign the variant is wrong. Fix the variant and delete the overrides.

## Type

- Load fonts with a `<link>` in `index.html`, with `preconnect` for the font host, or install a font package if the project already does that. A CSS `@import` has to be the very first rule in the file or it is ignored, which is easy to get wrong in `index.css`.
- Add the family to `fontFamily` in `tailwind.config.ts` as `sans`, and a mono as `mono`, each with a real fallback stack, then set `font-sans` on the body.
- Use `tabular-nums` on every figure, and `font-mono` for meta and counts when the direction calls for a mono.
- Check that the font really loads in the preview. A fallback font is the most common reason a restyle looks flat.

## Dark and light

- If the project has a theme toggle, restyle both themes, and look at both. If it has only one, restyle that one and do not add a toggle.
- Do not hide a weak design behind dark mode. Contrast and hierarchy have to hold in either.

## Images

- Put generated or supplied images in `src/assets/` and import them (`import hero from "@/assets/hero.webp"`), so the bundler handles them. Use `public/` only for files that need a fixed URL, like the favicon or the social preview image.
- Give every image fixed `width` and `height` and a real `alt`, and load the hero image eagerly. Below the fold, lazy loading is fine.
- A generated image never carries text, buttons or a logo. All of that is real text in the page.
- If you have no image generation tool, the user can generate the image elsewhere and attach it in the chat. Leave an empty slot until then, as described in [visuals.md](visuals.md).

## Language and direction

- `lang` goes on the `<html>` element in `index.html`, and `dir="rtl"` too for right to left screens. A Lovable project often ships with `lang="en"`, which is wrong for a Portuguese or Arabic product, so check it.
- In RTL, replace `ml-*`, `mr-*`, `pl-*`, `pr-*`, `left-*`, `right-*` and `text-left` with `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*` and `text-start`.

## Leave alone

- `src/integrations/supabase/` and `.env`, which Lovable generates and locks.
- Supabase tables, policies, edge functions, auth flows and every data call.
- Routes, route guards, form field names, validation, ids and `data-testid` values.
- Component props and exported names.

If a visual fix would need one of these, skip it and write it in the report as something for the user to decide.

## Look at the result

- Open the preview and look at the first screen, a mobile width around 375px, and the dark theme if there is one. If you cannot see the preview, say so in the report instead of claiming it looks right.
- Check the browser console for new errors, like a missing import or a token used in a class but not mapped in the config.
- A class that uses a token you never mapped renders as nothing. When a color looks wrong, check the mapping first.

## Modes and cost

- In a plan or chat mode, deliver the audit and the direction and wait. Edits start once the user approves and the project is in a mode that edits.
- Every message costs credits. Read the files once, plan all nine passes, then write them together, and keep the report short.

---

Adapted for Lovable from unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0. Keep this credit in copies and adaptations.
