# AGENTS.md

## Toolchain (mise)

This project uses [**mise**](https://mise.jdx.dev) to pin tools, expose tasks, and wire git hooks. `mise.toml` is the source of truth. Don't install tools by hand or add ad-hoc scripts; add a mise tool or task instead.

**Setup** (once, and per new worktree): `mise run setup`.

**Run via mise.** The git hooks run `mise run check` and the tests; run them by hand outside the hooks or before you call work done. A few examples, not the full list:

```sh
mise run check          # all linters/formatters/validators (alias: lint); add --fix to auto-fix
mise run build          # vendor deps into src/ and zip the .alfredworkflow (--version stamps info.plist)
mise run test           # tests (placeholder — none yet)
mise tasks              # discover every task
mise run <task> --help  # a task's flags
```

Prefer `mise run <task>` over calling the tool directly, so local, hooks, and CI stay in sync.

## Git hooks (hk)

`mise run setup` installs the hooks (on Git 2.54+ they live in git config, so an empty `.git/hooks/` does not mean no hooks). Commits run the [hk](https://hk.jdx.dev) commit gates on staged files, and a push runs the push gates and tests; CI runs the lint gates as `mise run check`, so a green commit is not yet a green CI. Fix failures with `mise run check --fix`. For a shorter loop, target steps with `mise run check --step <name>` or skip them with `--skip-step <name>`. Don't disable steps to push a commit through; `git commit --no-verify` skips hooks for a WIP commit.

## Releases

Merging to `main` with a bump label (`major` / `minor` / `patch`) tags, builds the `.alfredworkflow`, attests provenance, and publishes a GitHub Release. Use `skip-release` when the change should not cut a version. Category labels (`feature`, `bug`, `docs`, `ci`, …) only group the generated notes. Manual RC: Actions → Release → `prerelease: true`.

## Project notes

- `src/` holds the workflow source (`repos.py`, `update.py`, `info.plist`) **and** vendored third-party deps (`workflow/`, `docopt.py`, `*.dist-info/`) that `mise run build` installs into it. The vendored paths are gitignored and excluded from linting (see `.config/hk.pkl`'s `commonIgnores`); never edit or lint them.
- `info.plist` carries a placeholder version (`1.3.37`). `mise run build --version vX.Y.Z` stamps the real version into a throwaway copy at build time, then restores the placeholder. Git tags are the source of truth for shipped versions (`pyproject.toml` version is informational only).
- `mise run clean` removes `build/` and the vendored deps from `src/`.

## Extending the setup

Changing tools, tasks, env, mise hooks, or pre-commit hooks? Edit the config, don't bolt on scripts, run `mise fmt` after editing `mise.toml`, then run `mise run check`. Where things live:

- **`mise.toml`**: the source of truth for `[tools]`, `[env]`/`[vars]`, `[tasks]`, `[hooks]`, `[doctor.checks]`, and `[settings]`.
- **`mise.lock`**: resolved versions plus checksums for every target platform. Commit it, and the dependency graphs it keeps in `.mise/locks/` for Python-packaged tools; regenerate both with `mise lock` after a `[tools]` change (the `mise-lock` commit gate fails until you do).
- **`.config/mise/`**: project-local state, including the gitignored `/setup` stamp read by `setup`, the `enter` hook, and `mise run doctor`. `.config/mise/tasks/shared.toml` holds the tasks shared across repos (linked via `[task_config] includes`) — never edit it. Repo-specific file tasks (`build`, `clean`) live beside it in `.config/mise/tasks/`.
- **`.config/hk.pkl`**: the pre-commit and `check` pipeline (linters and formatters, in Pkl). Add or edit a lint step here in `commitGates`, `pushGates`, or `testGates`; linter configs live beside it in `.config/`.

For tool, task, and hook syntax, see the [mise](https://mise.jdx.dev) and [hk](https://hk.jdx.dev) docs.
