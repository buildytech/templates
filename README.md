# BuildY templates

The starting points of a new [BuildY](https://github.com/buildytech/vibechat-desktop) project. BuildY is an AI website
builder on your own server: you pick a template, and the coding agent edits that code with a live preview.

Each folder under `templates/` is a complete standalone app with its own pinned Bun version, lockfile and
`bun run verify`. `templates.json` lists them (picker order, first is the default). `vibechat-server` embeds this
repository through the git submodule `server/third_party/templates` and copies a folder as the first commit of a new
project.

| Id | Stack | What |
| --- | --- | --- |
| [`svelte`](templates/svelte) (default) | Vite 8, Svelte 5, Tailwind 4, UI8Kit, Bun | mobile-first site: header, mobile Sheet menu, dark mode, hero, features, CTA, footer; JSON fixtures; Istok Web; ui8kit/contract rules |
| [`react`](templates/react) | Vite 8, React 19, Tailwind 4, UI8Kit, Bun | the same site with the same DOM and ARIA |
| [`templ`](templates/templ) | Go 1.27, templ, PocketBase, Tailwind 4, UI8Kit | [fastygo/starter](https://github.com/fastygo/starter) at a pinned commit, as a checked layer over `empty` (`layer.json`, ADR 0004); the same runtime as BuildY Chat's Go templ export |
| [`empty`](templates/empty) | Blank workspace | no project files (only `.gitkeep` in this repo so git keeps the folder); hosts create a git repo with an empty first commit. Import a Svelte, React or Go templ ZIP, or add files |

```bash
cd templates/svelte   # or react
bun install --frozen-lockfile
bun run verify
```

`verify` of the UI8Kit starters: `ui8kit check` (installed primitives unchanged), `rules:check` (no bare tags, raw HTML,
inline style or literal text; Block root), `lint:px` (ui8px 8+4 gate, max 0), type check, build.

The server also has host-only profiles that are not in this manifest and are reached by ZIP import only (a Go site
with `main.go` at the root, and Rust): see
[first project](https://github.com/buildytech/vibechat-desktop/blob/main/docs/getting-started/first-project.md).

## Documentation

- [Contributing](CONTRIBUTING.md): adding a template, the checks, the rules.
- [Decision records](docs/adr/README.md).
- [Security policy](SECURITY.md).
- [AGENTS.md](AGENTS.md): instructions for coding agents working in this repository.

## License

MIT, © 2026 BuildY. Each template carries its own `LICENSE` for the projects made from it. Istok Web: SIL OFL 1.1.
