# Bear Agent — brand guide

Bear Agent is built on the Hermes Agent core. The agent engine, CLI command (`hermes`), config
keys, environment variables and storage paths keep their upstream names so upstream fixes keep
merging cleanly; everything a person *sees* in the web surfaces says **Bear**.

## Mark

| File | Use |
|---|---|
| `apps/desktop/src/assets/bear-mark.svg`, `web/public/bear-mark.svg` | Full-colour mark: honey bear on an umber tile |
| `apps/desktop/src/assets/bear-glyph.svg` | One-colour glyph, used as a CSS mask (holes are even-odd subpaths, no `<mask>`) |
| `apps/desktop/public/bear-mark.png`, `apps/desktop/public/apple-touch-icon.png` | Raster mark (512 / 180 px) |
| `web/src/components/BearLogo.tsx` | Inline mark + "Bear Agent" wordmark for the dashboard |
| `ui-tui/src/banner.ts` | Terminal banner (BEAR-AGENT block letters) and the braille bear hero |

## Colour

| Role | Value |
|---|---|
| Honey (brand fill) | `#f5a524` |
| Honey deep (gradients) | `#e0761a` |
| Honey ink on light | `#8f5200` |
| Honey ink on dark | `#ffbf5c` |
| Umber (ink on honey, darkest ground) | `#1a120b` |
| Dark canvas | `#0f0b08` – `#18120d` |
| Light canvas | `#f7f3ee` |

Where they live:

- **Webapp / Desktop** — `apps/desktop/src/app/redesign/tokens/raw.css` (primitives; the
  `--portal-raw-blue` token name is kept so every role follows it) and
  `apps/desktop/src/themes/portal.ts` (the default "Bear" skin). Contrast duties are enforced by
  `portal-accent-contrast.test.ts`.
- **Dashboard** — `web/src/themes/presets.ts` (`default` = "Bear Honey"), `web/src/index.css`
  (first-paint defaults) and `web/src/bear-skin.css` (the modern layer over the inherited design
  system: sentence case, rounded corners, honey buttons, soft cards).

## Type

- Webapp: Mona Sans (bundled) for display at 700 and body; JetBrains Mono for code.
- Dashboard: Inter (body), Plus Jakarta Sans (headings), JetBrains Mono (code), from Google Fonts
  with system fallbacks.

## Copy

User-visible strings say "Bear" / "Bear Agent". Strings the backend matches or emits (error
sentences, the "Hey Hermes" wake phrase, header names such as `X-Hermes-Session-Token`) are left as
they are until the Python side is renamed with them.

## The `bear` command

`bear` is a convenience launcher published next to `hermes` (`~/.local/bin/bear` on Linux/macOS,
`bear.cmd` on Windows) that runs the same `hermes` launcher. It is a wrapper, not a second entry
point, because the updater and gateway identify their own processes by the `hermes` executable
name. Every `hermes …` command works as `bear …`.

## Links

Community and help links point at the Bear Agent Discord (`https://discord.gg/WQxUfj9X5x`) and the
`RPxGoon/bear-agent` GitHub repository; docs links point at `website/docs` on GitHub. Third-party
provider names (including Nous Portal as one inference provider among many) stay as they are.
