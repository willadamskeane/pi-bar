# willadamskeane/pi-bar — personal fork

Fork of [tianrendong/pi-bar](https://github.com/tianrendong/pi-bar) with two local patches. Everything else tracks upstream.

## Patches on `main`

1. **Local sessions follow the session model; cloud sessions prefer fast models** (`extensions/status-footer.ts`, `getFastProgressModelAuth`).
   On local providers (`ai-workstation`, `songe`, `llama.cpp`, `ollama`, `lmstudio`), pinning a different model forces
   the local server to unload and reload GPU weights between checkpoints, so the fork resolves auth from `ctx.model`
   first. On cloud providers (Claude, Codex, Gemini, etc.), the fork honors an explicit `progressModel` pin first and
   then `FAST_PROGRESS_MODELS` (`google-ai-ultra/gemini-3.5-flash-lite`, `openai-codex/gpt-6-luna`, `openai-codex/gpt-5.4-mini`,
   `anthropic/claude-haiku-5-5`, etc.) so frontier models do not burn quota or hit the 2s checkpoint timeout, falling back
   to `ctx.model` only when no faster model has credentials.

2. **The active task replaces pi's working status text** (`FooterProgressEngine.publish`).
   Upstream renders the task inside the footer, which grows to two lines when the terminal cannot fit everything and
   makes the editor jump as tasks appear and disappear. The fork pushes the task text into
   `ctx.ui.setWorkingMessage()` instead, so it replaces the `── ⠏ Working... ──` row above the editor, the editor
   never moves, and the footer stays a single `model ❯ thinking ❯ context` line. A new turn or session start
   restores pi's default working text.

3. **Model labels follow the provider-registered display name** (`formatModelName`).
   Upstream renders the model id. The fork renders `Model.name` when a provider supplies one, so catalog renames
   (the AI workstation publishes `model_name` from `etc/ai-workstation/model-profile.json`) show up without a pi-bar
   mapping. It strips a trailing ` (default)` routing marker and a blank name falls back to the id with its
   namespace and trailing date stamp removed.

## Install

```bash
pi remove npm:pi-bar          # if the npm package is configured
pi install git:github.com/willadamskeane/pi-bar
```

Pi clones the fork, resets it to the remote `main` on each start/`/reload`, and reconciles when the branch moves.

## Keeping up with upstream

`.github/workflows/sync-upstream.yml` runs daily (and on `workflow_dispatch`). It fetches
`tianrendong/pi-bar` `main` and rebases the fork's `main` onto it, then force-pushes with a lease.

- If the rebase is clean, the fork moves forward and the next Pi start picks the new commit up.
- If a patch conflicts with upstream, the workflow fails (GitHub notifies the repo owner) and the fork stays on
  the last good commit. Rebase locally, resolve, and push:

  ```bash
  git fetch upstream
  git rebase upstream/main
  git push --force-with-lease origin main
  ```

`main` is the fork's default branch, so scheduled workflows are allowed to run from it. Do not expect this fork's
`main` to stay a byte-for-byte mirror of upstream — it always carries these patches on top.

## Tests

```bash
npm install
npm test          # node:test via tsx
npm run check     # tsc
```
