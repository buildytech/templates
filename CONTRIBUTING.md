# Contributing

## Checks

```bash
bun scripts/check-manifest.ts           # templates.json is valid and matches the folders
cd templates/svelte                     # or react
bun install --frozen-lockfile
bun run verify
```

`verify` of the UI8Kit starters: `ui8kit check` (installed primitives unchanged), `rules:check` (no bare tags, raw HTML,
inline style or literal text; Block root), `lint:px` (ui8px 8+4 gate, max 0), type check, build. The `templ` layer is
checked by `scripts/templ-layer.ts` and built by CI with Go ([ADR 0004](docs/adr/0004-go-templ-layer.md)).

## Adding a template

1. `templates/<id>/` with `package.json` (`verify`, `engines.bun`), `bun.lock` (format v1), `.bun-version`,
   `AGENTS.md`, `LICENSE`, `index.html`, `vite.config.ts` (dev server on 127.0.0.1, HMR port from env).
2. An entry in `templates.json` (`runner: "vite-bun"`); `bun scripts/check-manifest.ts`.
3. CI picks it up from the manifest (`--matrix` lists only templates with a runner that can `verify`). The host gets
   it with the next submodule pin in vibechat-desktop.

A template with a new stack also needs a runner in vibechat-desktop
([runners](https://github.com/buildytech/vibechat-desktop/blob/main/docs/concepts/runners-and-adapters.md)).

The `empty` template is the exception: `runner: "none"`, no project files. The folder keeps only `.gitkeep` so git
tracks it; hosts skip that file and make an empty first commit.

## Rules

- Push to `main`; no force-push, no `--no-verify`.
- English only in code, comments and docs. Translations live in i18n JSON files.
- No secrets in a template: a project made from it is the user's, and its files reach the agent.
- A decision that changes the manifest or the starter set is an ADR in `docs/adr` ([index](docs/adr/README.md)).
