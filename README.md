<p align="center">
  <img src="docs/logo-ghost-wave-effect.svg" alt="Reasonix shadcn" width="360"/>
</p>

<p align="center">
  <strong>Reasonix Desktop · shadcn/ui edition</strong>
</p>

<p align="center">
  A desktop coding agent, restyled on <a href="https://ui.shadcn.com/">shadcn/ui</a>'s neutral design system.
</p>

<p align="center">
  <strong>English</strong>
  &nbsp;·&nbsp;
  <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/teee32/reasonix-shadcn/releases/latest"><img src="https://img.shields.io/badge/download-macOS-000?style=flat-square&labelColor=161b22&logo=apple&logoColor=white" alt="Download for macOS"/></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-8b949e?style=flat-square&labelColor=161b22" alt="MIT"/></a>
  <a href="https://github.com/esengine/DeepSeek-Reasonix"><img src="https://img.shields.io/badge/upstream-DeepSeek--Reasonix-58a6ff?style=flat-square&labelColor=161b22&logo=github&logoColor=white" alt="Upstream"/></a>
</p>

<br/>

## Download

Grab the latest build from **[Releases](https://github.com/teee32/reasonix-shadcn/releases/latest)** — no toolchain, no build step.

| Platform | File |
| --- | --- |
| macOS (Apple Silicon + Intel) | `Reasonix-shadcn-macOS-universal.zip` |

Unzip and drag `reasonix-desktop.app` into `/Applications`.

The app is self-signed rather than notarized, so macOS asks once on first
launch. Right-click the app → **Open** → **Open**, or clear the quarantine flag:

```bash
xattr -dr com.apple.quarantine /Applications/reasonix-desktop.app
```

<br/>

## What it looks like

<p align="center">
  <img src="docs/shadcn-desktop-dark.jpg" alt="Dark theme" width="900"/>
</p>

<p align="center">
  <img src="docs/shadcn-desktop-light.jpg" alt="Light theme with the file browser" width="900"/>
</p>

<p align="center">
  <img src="docs/shadcn-desktop-creation.jpg" alt="Creation mode" width="900"/>
</p>

<br/>

## What changed

This is a visual layer over [Reasonix](https://github.com/esengine/DeepSeek-Reasonix).
Behaviour, layout structure, and interactions are untouched — only how it looks.

**Colour.** The orange accent and saturated status hues are replaced by
shadcn's hueless neutral scale. Primary actions are near-white in dark mode and
near-black in light, the way shadcn ships them.

**Themes.** All six directions map onto an authoritative shadcn base scale, so a
direction only shifts the scale's hue — lightness steps, border alphas, ring,
and radius stay identical across all six:

| Direction | shadcn base |
| --- | --- |
| Graphite | Neutral |
| Aurora | Mauve |
| Slate | Zinc |
| Carbon | Taupe |
| Nocturne | Mist |
| Amber | Olive |

**Geometry.** Radii were a mix of 7/8/9/11/12px; they now derive from one base
(`0.625rem`) into an `sm / md / lg / xl` ladder. Focus is shadcn's 3px
`ring/50` with a border shift. Shadows drop to the `xs / sm / md` steps.

**Primitives.** Button (plus ghost and secondary variants), input, dropdown
menu, dialog, badge, tooltip (now inverted), toast, card, and the composer all
follow shadcn's control scale — `h-9` / `h-8`, `rounded-md`, `gap-2`.

**Layouts.** The classic and workbench layouts were re-spaced to the same
density: the sidebar's primary action lost its gradient and coloured glow, the
search field became a proper input, panel cards gained interior padding, the
status bar dropped its `|` separators, and the workbench dock switcher became a
real shadcn Tabs list.

The stylesheet ends up **smaller** than before — app-shell CSS went from 110.4
to 107.0 KiB gzipped, because the six theme directions now share one derived
skeleton instead of repeating ~90 tokens each.

<br/>

## Building from source

Requires Go 1.24+, Node 24+, pnpm 10, and the pinned Wails CLI.

```bash
make wails-install                      # installs the Wails CLI at the pinned version
cd desktop && wails build -platform darwin/universal
```

For development with hot reload:

```bash
./dev
```

<br/>

## Credits

Built on **[esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix)**
by the Reasonix contributors — the agent engine, the desktop shell, and
everything under `internal/` are theirs. This fork only restyles the frontend.

Design language from **[shadcn/ui](https://ui.shadcn.com/)**.

Licensed under [MIT](./LICENSE), same as upstream.

---

## Acknowledgements

This project is inspired and supported by the [LINUX DO](https://linux.do) community.
