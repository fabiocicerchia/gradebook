# AGENTS.md

Guidance for AI coding agents working in this repo. `CLAUDE.md` only imports
this file, so every agent reads the same instructions.

## Project

Two independent Python programs that grade a repository against a weighted
rubric and say which fix buys the most points. `gradebook-tests/` scores the test
suite; `gradebook-code/` scores the code it covers. Each is one module with a
console-script entry point, its own `pyproject.toml` and its own pytest suite;
they share these docs, the Makefile and a CI job, and nothing else.

**Standard library only, both of them.** `dependencies = []` in both
`pyproject.toml` files is a feature, not an oversight — these tools get pointed
at other people's repos, and an install that drags in a tree is a tool nobody
runs on a whim.

## Project commands

What the shared verbs do in this repo, and the ones only it has. `make setup`
does more here than the shared text says: it also installs both tools.

```sh
make install      # pip install both tools
make setup        # Editable installs of both tools, dev tooling, and the pre-commit hook
make run          # Run one tool from the checkout (TOOL=gradebook-code, ARGS=--help)
make format       # Format everything the gate checks — both tools, and the extension
make analyze      # Scan the tree the way CI does — vulnerabilities, misconfig, secrets
make build        # Not applicable — nothing is compiled here
make test         # Run both suites
make test-tests   # Run the gradebook-tests suite
make test-code    # Run the gradebook-code suite
make test-nvim    # Run the Neovim plugin specs (needs nvim)
make ext-build    # Compile the VS Code extension
make ext-package  # Build the VS Code extension into a .vsix
make ext-install  # Build the VS Code extension and install it
make ext-publish  # Publish the .vsix to both marketplaces
make clean        # Remove caches and build artifacts
```

Each tool also works alone: `cd gradebook-code && pytest -q`.

## Project conventions

- **No evidence is not zero.** A dimension with nothing to measure — no git
  history, no interfaces, no inheritance — is left *unscored* and the remaining
  weights renormalise. Never score an absent signal as zero; it punishes a repo
  for what it does not have and silently sinks the number.
- **Weights add to 100** per tool, and `--list-dimensions` prints them. Changing
  a weight changes every published score, so it is a `feat!:`, not a tweak.
- **Every red flag carries `file:line`.** A score is not actionable; the flags
  are the product.
- **Read-only.** No config file, no build, no test run, no network. A pass over
  the working tree plus `git log` — keep it that way.
- **Generated and minified files are skipped, not scored**, and the count is
  reported. Adding a detector means adding it to that skip list too.
- `CHANGELOG.md` and `version.txt` are written by release-please from the commit
  messages (`feat:`/`fix:` set the version bump). Don't edit either by hand: the
  `[Unreleased]` rule in the shared conventions does not apply here.

## Releases

release-please runs in **manifest mode**: `release-please-config.json` lists
every file that carries the version, so merging the release PR moves
`version.txt`, `CHANGELOG.md`, both `pyproject.toml` files and both module
`VERSION` constants together. A version string added anywhere else needs an
`x-release-please-version` annotation on its line and an entry in
`extra-files`, or it will silently drift from the tag.

`release.yml` runs release-please **twice** on purpose — phase 1 cuts the draft
release, the extension job attaches the VSIX, `publish-release` publishes the
draft (which is what creates the tag), and only then does phase 2 open the next
release PR. Collapsing them back into one job leaves release-please computing
the next PR while the release is still a draft, so there is no tag for the
version already in the manifest: it loses its anchor, walks the whole history
and opens a PR re-releasing everything, forever.

The first release was pinned to 0.1.0 with `release-as`, because release-please
defaults an untagged repo to 1.0.0. That pin is gone now that `v0.1.0` exists —
left in place it would have pinned every later release to the same number
and stopped `feat:` bumping anything. Versions are ordinary semver from
here: `fix:` patch, `feat:` minor, and while this is 0.x a breaking change
does not need a major bump.

## Editors

`extensions/vscode` and `extensions/nvim` are thin clients: the scoring lives
in the two modules and nowhere else. No LSP — VS Code talks to
`server/gradebook_server.py` over newline-delimited JSON on stdio, and the
nvim plugin shells out to the two CLIs.

- The scan server is **standard library Python**, and it imports the two
  modules rather than re-implementing anything, so `dependencies = []` still
  describes everything that ships to PyPI. The Node toolchain is build-time,
  for `extensions/vscode` only.
- Scanning is whole-repo, never per-file: hotspots need `git log` and
  duplication is cross-file, so `collect()` takes a directory.
- Findings with no line to point at — `dependency-cycle` puts `a -> b -> a` in
  `file` with `line: 0` — go to the score view and the Findings panel, never
  onto a guessed path. Nothing is dropped on the way there: the flags are the
  product.
- The scan server's protocol is the portfolio's: newline-delimited JSON, the
  result flattened into `{id, ok, ...}`, a `ready` event on `id: 0`, and
  `sys.stdout` swapped for stderr so a stray print cannot desynchronise the
  stream.
- Severity comes from `severity_for(kind)` in each tool, bucketed from
  `FLAG_ORDER`. A new detector needs an entry in `FLAG_ORDER`; the tests fail
  otherwise, and so does `extensions/nvim/tests/severity_order_spec.lua`.
- `lua/gradebook/core.lua` has no `vim.` calls, on purpose — that is what lets
  the specs cover it without an editor.

## Guardrails

- Don't add dependencies. Zero is the number, in both packages.
- Don't merge the two tools. They answer different questions and are useful
  separately; the shared folder is documentation, not coupling.
- `gradebook-code` rates `gradebook-tests` a **D** (53/100), mostly for being
  one 2,277-line god file with 16 functions past the complexity limit. It is
  right, and `docs/gradebook-code.md` says so — don't quietly drop that
  admission while refactoring.
- Ask before large refactors or destructive operations.

<!-- BEGIN MANAGED — do not edit below this line. -->
<!-- Synced from the shared config. The drift check diffs this region only;
     everything above it is yours. A local edit below this marker is drift and
     the next sync overwrites it. -->

## Commands

FC-GEN-057: the same eight verbs in every repo, so `make test` means the same
thing everywhere. FC-GEN-058: a verb this repo cannot support must **fail** —
`ci.yml` runs `make test`, and a stub that exits 0 is a green badge measuring
nothing. Wire it, or declare it under `## Not applicable` in README.md.

```sh
make help     # Show this help
make setup    # Install the pre-commit hook
make lint     # Run all pre-commit checks on the whole tree — the gate
make format   # Rewrite what the gate can fix
make install  # (wire this up)
make build    # (wire this up)
make run      # (wire this up)
make test     # (wire this up — ci.yml runs it)
make analyze  # (wire this up)
```

All eight verbs ship here (FC-GEN-057). The unwired ones fail with a message
saying so; wire them, or turn them into declared no-ops that exit 0 and print
why they do not apply, listed under "Not applicable" in the README
(FC-GEN-058).

## Tooling

Shared config — the GitHub workflows, `.pre-commit-config.yaml`,
`.editorconfig`, `.hadolint.yaml`, the managed region of `SECURITY.md` — is
managed centrally. Edit it there, not here; a local edit is drift and the next
sync overwrites it. A project's own security sections (a trust model, how to
verify a release) go below `SECURITY.md`'s `END MANAGED` marker, where the sync
never reaches.

- `make setup` installs the pre-commit hook, and that is the whole of it.
  Don't add a `.githooks/` directory: `core.hooksPath` replaces `.git/hooks/`
  wholesale, so setting it silently stops every pre-commit hook from running.
- Hooks are pinned by commit SHA with the tag in a trailing comment. A tag can
  be moved, a SHA cannot.
- **`make lint` is the gate, and it must stay the whole gate.** It runs
  `pre-commit run --all-files`, nothing narrower. `ruff check .` here while
  `.pre-commit-config.yaml` also pins `ruff-format` means the target stops
  predicting CI, which is its only job.
- **The `quality` job is a checkout plus `pre-commit/action`.** `actionlint`,
  `editorconfig-checker` and `typos` used to run there as CI-only steps ahead of
  pre-commit, fail-fast — so nothing local reproduced them and a typo meant the
  hooks never ran at all. All three are pre-commit hooks now. Add a step to the
  workflow only for something that genuinely has no hook.
- **`_typos.toml` is where a false positive gets recorded**, with a comment
  explaining why the word is real — never `extend-exclude` on a whole file.
  `typos` reads a release-please CHANGELOG link label (`[e93ba88]`) as prose,
  and rejects real words like `noet` (the vim modeline) and `enew` (Neovim's
  empty buffer).
- **Tool versions are pinned here, and your host's may differ.** If a check
  passes locally and fails in CI, suspect version skew first and reproduce with
  the pinned one (`uvx ruff@<pinned rev>`).
- **Dependabot is the only bot watching dependencies.** Renovate was removed:
  both watched `github-actions`, which meant two pull requests per bump, one
  auto-merged and one going stale. Dependabot *alerts* are a separate product
  and stay on, managed by `apply-settings.sh`.

## Conventions

- Match existing style; don't reformat unrelated code.
- Conventional Commits for messages (see CONTRIBUTING.md).
- Update CHANGELOG.md (`## [Unreleased]`), docs/, and examples/ with behavior changes.
- Never commit secrets; CI runs gitleaks. Keep `.env` out of git.
- 120 columns, enforced by `.editorconfig` and `editorconfig-checker`. Markdown
  is exempt: prose reflows, a table row does not.

## Landing page (`docs/index.html`)

Every shipping repo carries one: a single self-contained page served by GitHub
Pages next to the mkdocs build. `docs/index.html` in the skeleton is the
template — the fill-in order, the accent palette per cluster, and the rules are
in the comment at the top of that file. The parts that are not style
preferences:

- **`site_description` in `mkdocs.yml` is the tagline.** Reuse it verbatim so
  the landing page, the docs site and the GitHub description cannot drift.
- **The description comes from the README preamble** — the paragraphs before the
  first `##`. Lifting from further down is how a pasted terminal table ends up
  as the page description.
- **Accent colour comes from the cluster** (platform blue, security orange-red,
  CLI cyan-indigo, GreenOps green), not from taste. A project takes its own
  colour only when the colour means something.
- **No external requests** — no CDN, no font, no analytics.
- **Claim only what the repo backs.** If the image is not published yet, show
  the local `make build`, not a `docker pull` that 404s.

Skip it entirely for repos with no implementation: a landing page with an
install command for code that does not exist is the worst kind of claim.

<!-- END MANAGED -->
