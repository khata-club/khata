# Khata.club

[Calm Kit](packages/ui) is a Vue 3 component library in a pnpm and Turborepo workspace.

Requires Node `^22.18 || >=24.12` and pnpm (via `corepack enable`).

```bash
pnpm install
pnpm storybook        # Calm Kit Storybook at http://localhost:6006
pnpm build            # build the component library
pnpm typecheck
pnpm test
pnpm lint
pnpm format
```

## Calm Kit (`@khata/ui`)

The UI package implements the Calm Kit design system. It uses Tailwind v4 for
styling, [Reka UI](https://reka-ui.com) primitives for interactive behaviour, and
Storybook for documentation.

| Import                 | Use                                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------- |
| `@khata/ui`            | Vue components and helpers (`cn`)                                                       |
| `@khata/ui/fonts.css`  | Self-hosted Quicksand + Geist Mono                                                      |
| `@khata/ui/theme.css`  | Tailwind theme (colours, type scale, radii, shadows, motion) for apps that run Tailwind |
| `@khata/ui/styles.css` | Precompiled CSS for apps without Tailwind                                               |

Apps that run Tailwind use these imports.

```css
@import 'tailwindcss';
@import '@khata/ui/theme.css';
@source '../node_modules/@khata/ui/src';
```

The `--motion-scale` multiplier controls motion across the kit. A value of `0`
disables motion and applies automatically for users who prefer reduced motion.
The `--depth-scale` multiplier controls shadow strength. Storybook exposes these
as the **Motion** and **Depth** toolbar controls.
