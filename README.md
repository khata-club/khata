# Khata.club

pnpm + Turborepo monorepo.

| Path             | Package        | Description                                                                                                                                        |
| ---------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `apps/web`       | `@khata/web`   | Vue 3 + Vite application                                                                                                                           |
| `packages/ui`    | `@khata/ui`    | Vue 3 component library, with Storybook                                                                                                            |
| `packages/glass` | `@khata/glass` | Liquid Glass component library, with Storybook                                                                                                     |
| `apps/money`     | `@khata/money` | Personal finance app with a Vue SPA, a Hono Worker backed by Cloudflare D1, Better Auth (Google), and GA4. See [its README](apps/money/README.md). |

Requires Node `^22.18 || >=24.12` and pnpm (via `corepack enable`).

```bash
pnpm install
pnpm dev              # web app at http://localhost:5173
pnpm storybook        # Calm Kit Storybook at http://localhost:6006
pnpm storybook:glass  # Glass Kit Storybook at http://localhost:6007
pnpm build            # production builds
pnpm typecheck
pnpm test
pnpm lint
pnpm format
```

Apps depend on their UI kits through `workspace:*`. In development, Vite resolves
the kits to source via the `development` export condition for HMR. Production
builds and type checking use the built `dist`.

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

## Glass Kit (`@khata/glass`)

Glass Kit recreates the Calm Kit component set in Apple's Liquid Glass style.
It uses Tailwind v4, [Reka UI](https://reka-ui.com), and Storybook. Components
have a `G` prefix. The kit shares chart scales, colour maths, and motion
composables from `@khata/ui`.

| Import                    | Use                                                                                |
| ------------------------- | ---------------------------------------------------------------------------------- |
| `@khata/glass`            | Vue components and helpers (`cn`, `useTheme`, `useSlidingIndicator`)               |
| `@khata/glass/fonts.css`  | Self-hosted Inter, with San Francisco used where available                         |
| `@khata/glass/theme.css`  | Tailwind theme with colour roles, text styles, radii, springs, and glass materials |
| `@khata/glass/styles.css` | Precompiled CSS for apps without Tailwind                                          |

- **Glass** is used for bars, controls, menus, and sheets. Content sits on plain
  `surface` cards. The available materials are `glass-thin`, `glass-regular`,
  `glass-thick`, and `glass-tinted`.
- **Light and dark modes** follow the system. Set `data-theme="light"` or
  `data-theme="dark"` to pin the theme for a subtree.
- **Spring easing** uses `ease-smooth`, `ease-snappy`, and `ease-bouncy`.
  `--motion-scale` scales all durations and is set to `0` for users who prefer
  reduced motion.
- The kit uses an opaque material when Reduce Transparency or Increase Contrast
  is enabled, or when the browser lacks `backdrop-filter` support.

Storybook exposes **Theme**, **Backdrop** (plain, wallpaper, or busy content),
and **Motion** toolbar controls.
