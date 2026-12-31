# Mister Download Manager (MDM) — agent guide

Mister Download Manager (MDM) is a download manager for Windows in Rust (egui + storytold
craft-libs), laid out the way Internet Download Manager users expect. Start by reading
[README.md](README.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Rules

1. **Clean room.** MDM contains no code, binaries, artwork, icons, sounds or text from
   Internet Download Manager or any other download manager. Never disassemble, decompile,
   debug-attach or patch any IDM file, and never bypass its licensing or trial. Behaviour is
   learned only from public documentation, screenshots and black-box use of a licensed copy.
   One exception, the maintainer's: the website's comparison page may show the other download
   managers' own logos (never IDM's), small, to identify them, with a notice that they belong to
   their owners and their sources in `website/assets/alts/SOURCES.txt`.
2. Every user-visible text goes through `crate::i18n`; run `python tools/i18n/extract.py`
   after adding one.
3. Windows-only calls live in `crates/app/src/win32.rs`, their Linux and macOS counterparts in
   `unix.rs`, and Android's in `android.rs`, which `unix.rs` re-exports; the rest of the workspace
   is safe, portable Rust (`unsafe_code = "deny"`). A feature works on every system, or says why
   it can't (`cfg` with a comment).
4. Fix root causes, keep data contracts aligned between producers and consumers, and verify the
   whole system end to end after each change. How: the `verify` skill (`.claude/skills/verify`); what to
   check by what a diff touches: [REVIEW.md](REVIEW.md). Every PR says `Verified:` and `Not verified:`.
5. Every PR updates [ROADMAP.md](ROADMAP.md): move its item to done (or add it), keep the
   statuses true. Public file: no security details beyond CHANGELOG's wording, no private notes.
   Its changelog entry is a file of its own, `changes/<branch>.md` (CONTRIBUTING.md, "Changelog
   entries"), never an edit of CHANGELOG.md, whose released sections only a release writes.
6. Every PR description shows what it changed in screenshots, as many as it takes: each changed
   window and state, before and after, light and dark, a long language (de) and right to left (ar);
   phone width for the website. The images live on the `pr-shots` branch (`<pr>/<name>.png`, never
   merged) and are embedded from `raw.githubusercontent.com/anefzaoui/misterdownloadmanager/pr-shots/`.
   Neutral test folders in shots, no IDM artwork. A change with nothing to see shows its proof
   (tables, logs) instead and says so.

## Commands

- `tools/dev/verify.sh` (Linux, macOS) / `tools/dev/verify.ps1` (Windows) — the one command before
  a push: fmt, clippy, the tests of the crates the diff touches, the lint rules, the catalogs and
  a real download through the lab server, then a `Verified:` / `Not verified:` block for the PR.
  `--base <ref>`, `--fast` (no tests, no smoke test), `--only <step>` (`-Base`, `-Fast`, `-Only`
  in PowerShell).
- `cargo build` / `cargo test` / `cargo clippy --all-targets -- -D warnings` / `cargo fmt --all` —
  workspace (CI denies warnings). The default build compiles BoringSSL from source (CMake,
  libclang, and NASM on Windows); `cargo build -p mdm-app --no-default-features` builds without it.
- One test: `cargo test -p mdm-engine <name>`; one end-to-end file:
  `cargo test -p mdm-app --test aria2_rpc` (`crates/<crate>/tests/*.rs`, against the lab server).
  A new or changed test runs 10 times: `python tools/ci/changed_tests.py --base origin/main --runs 10`.
- `python tools/ci/lint_rules.py --base origin/main` — what review kept asking for, as rules
  (REVIEW.md lists them; an exception is a `<rule>-ok: <reason>` comment).
- `python tools/release/changelog.py new Fixed` writes the branch's `changes/` entry; `check`
  checks every entry.
- `MDM_DATA_DIR=<empty folder> cargo run -p mdm-app` — the app on its own data, never on a real
  list; `MDM_OFFSCREEN=1` keeps its windows off the screen and `/show <window>` opens one.
- `tools/dev/check-cross.ps1` — clippy for Linux and macOS from Windows (needs Zig, see the
  script); `node tools/extension/e2e.mjs` — the extension in real headless browsers.
- `cargo run -p mdm-labserver -- --faults "rate=2M"` — test server (GET / lists the faults).
- `cargo run -p mdm-app -- --cli get <url> -o <dir>` — headless download with progress (the
  app's program runs the command line; `misterdownloadmanager-cli` is only its launcher).
- `tools/extension/pack.ps1` — build the extension for Chromium and Firefox into
  `target/extension/`; `node tools/extension/test.mjs` — its logic against fake browser APIs.
- `tools/installer/build.ps1` — the Windows installer and portable zip into `target/dist/`.
- `python tools/website/build.py --serve` — the website (and its 21 languages) on 127.0.0.1:8765;
  after changing its English (website/, docs/, CHANGELOG.md), `python tools/website/translate_site.py
  --all` sends only the new or changed texts (`--status` shows what each language lacks).
  `MDM_SITE_PREVIEW=1` builds the English pages with their language picker only (fast).
- Website design goes through the Impeccable skill (`/impeccable`, `.claude/skills/impeccable`):
  product truth in [PRODUCT.md](PRODUCT.md), the visual system in DESIGN.md, the site's
  direction contract in `.impeccable/surfaces/`; its hook checks every website edit.
- `tools/installer/build-linux.sh` / `build-macos.sh` — the Linux (AppImage, tar.gz, .deb, .rpm)
  and the experimental macOS (.dmg) downloads; run by `release.yml` on GitHub's runners.
- Windows: if `cargo` isn't on PATH in an old shell, prefix
  `$env:Path = "$env:USERPROFILE\.cargo\bin;$env:Path"`.

## Architecture

The whole of it is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md); what to know before opening a file:

- A Cargo workspace (`crates/*`, edition 2024, stable Rust 1.98); `fuzz/` is a workspace of its
  own (nightly), and `android/` is the Gradle project that runs `crates/android`'s `libmdm.so`.
- Dependencies point inward. `mdm-engine` downloads one file (probe, a pure segment planner,
  connection workers, resume state) and knows nothing of the UI: the app sees it only through
  its events. Sites whose links aren't the file's address have a module in `engine/src/sites/`,
  and the lab server plays each of them for the end-to-end tests.
- `mdm-app` is the one program: the window, `--cli` (`mdm-cli` is a library it runs) and
  `--headless` (the same `App`, its `tick` without eframe). `app.rs` holds the state and turns
  menu, key and IPC commands into actions; each dialog is its own module returning an `Outcome`.
  No painting code holds a colour or a size: they come from the active theme (`palette.rs`,
  `theme::colors()`, `theme::metrics()`).
- Everything outside reaches the app as an `mdm_ipc::Command` on one channel, answered on its
  next frame: the command line, the browser add-on (`extension/` → `mdm-nmhost` → ipc), the
  remote control (`mdm-remote`), aria2's RPC (`mdm-aria2`) and the MCP server (`mdm-mcp`).
  `mdm-ipc` owns what they share: the data folder, the capture and site rules, the add-on's IDs.
- Texts: `i18n::t`, `tc`, `tn`, `fmt`; data inside a sentence goes in through `i18n::ltr` or
  `i18n::isolate` (CI's `bidi-join` rule). `i18n/en.tsv` is generated by `extract.py`; in another
  catalog a PR only adds its own rows, marked `#, machine`.

## Working here

From the verify skill, which says the rest:

- Work in a git worktree of your own, never `git stash` (the stash is shared by every worktree),
  and one `CARGO_TARGET_DIR` per worktree.
- Tests and test copies listen on `127.0.0.1` only, and a test waits for the thing itself, never
  a fixed sleep; a flaky test is fixed or removed, never rerun.
- An agent's PR names its issues with `Refs #N`, never `Fixes`, `Closes` or `Resolves` (CI fails
  it): the maintainer closes the issue after the merge.
- The same check failing three rounds in a row: stop and report.

## Maintainer notes

The maintainer's private notes, when present, add to these rules:

@notes/CLAUDE.private.md
