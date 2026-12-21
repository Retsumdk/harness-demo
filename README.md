# Demo build — HARNESS

Built bundle for the live demo. **Source, server and CLI:**
[Retsumdk/harness](https://github.com/Retsumdk/harness) — this repository carries only the
built static files.

---

## What this is

The published build of HARNESS, a self-hosted AI workspace — chat, files, tools, agents,
plugins, modules and a CLI over one HTTP API. This repository carries only the static bundle:
no server, no dependencies, no build step. `index.html`, a hashed JS/CSS pair under `assets/`,
and a `404.html` that boots the app from any depth so a deep link or a reload lands on the
route instead of a host error page.

## Live demo

<https://retsumdk.github.io/harness-demo/>

The bundle runs the same client against an in-tab kernel over an in-memory workspace, so it
needs no server and no sign-up. Two consequences follow from that and are expected:

- The only model provider is `mock` — there are no API keys on a public page. Send
  `/tool fs.list {}` in chat and it calls a real workspace tool, so the tool loop is visible.
- Files you create are gone after a reload; conversations, agents and their runs survive,
  because they are held in `localStorage`.

## Get the full app (not the demo build)

The demo runs the client against an in-tab kernel over in-memory storage, so it cannot save
a file to disk, call a real model, or run an agent on a schedule. For that, run HARNESS itself:

```bash
git clone https://github.com/Retsumdk/harness.git
cd harness
bun install
bun run build:web
HARNESS_TOKEN=dev-token bun run start
```

Open <http://localhost:8787> and paste `dev-token`. Source, docs, the CLI, the plugin API and
the issue tracker are all in **[Retsumdk/harness](https://github.com/Retsumdk/harness)**.

## Serve it locally

Any static file server works. The build uses relative asset paths so it can live under a
sub-path:

```bash
python3 -m http.server 8080     # then open http://localhost:8080/
```

`.nojekyll` is present so GitHub Pages serves `assets/` as-is instead of running it
through Jekyll.

## How the bundle is produced

```bash
bun install
bun run build:demo   # vite build --config vite.demo.config.ts && bash scripts/finalize-demo.sh
```

`vite.demo.config.ts` builds `src/web/demo.html` with `base: "./"`; `finalize-demo.sh` renames
it to `index.html`, generates `404.html` through `src/demo/fallback.ts`, and fails the build if
that fallback document still carries relative asset paths.

## Requirements

A browser with ES modules and `localStorage`. Nothing else — no runtime, no API key, and no
network calls beyond the bundle itself.

## License

[MIT](LICENSE) © Retsumdk
