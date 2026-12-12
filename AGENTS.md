# sbk-gui contributor instructions

These instructions apply to the entire repository unless a more specific `AGENTS.md` in a subdirectory overrides them.

## Product

- `sbk-gui` is a desktop viewer and extractor for `.sbk` Minecraft world archives. It browses an archive's contents, extracts files and folders, verifies archives, and searches region files by coordinates. Platforms: Linux, Windows, macOS. Desktop only, no mobile.
- The GUI does not implement the archive format. Reading, extraction, and verification go through the `sbk` crate. Do not reimplement format parsing, checksum handling, or path validation here.
- Treat every `.sbk` being opened, and every name inside it, as untrusted input.

## Workflow

**Write tests first where a test can exist.** Rust logic that does not need a running Tauri app (helpers such as `resolve_threads`, `prettify_json_file`, `walk_and_prettify`) gets a failing test first, then the implementation. The repository has no frontend test runner; do not add one unless asked. Verify UI changes by running the app (`npm run tauri dev`) and exercising the affected flow.

## Commands

```bash
# Node 24 is required (run in a fresh shell first)
nvm use 24

# Type-check the frontend
npx tsc --noEmit

# Check formatting
npm run format:check
npm run format          # fix

# Check the Rust backend
cd src-tauri && cargo check

# Run the app in development
npm run tauri dev

# Production build
npm run build
npm run tauri build
```

`build.sh` in the repository root builds the full app, including prerequisites.

## Architecture

### Stack

- **Frontend**: React 19, TypeScript, Vite, CSS Modules.
- **Backend**: Tauri v2 (Rust). Archive access through the `sbk` crate.
- **State**: Zustand stores in `src/store/`: `useArchiveStore`, `useNavStore`, `useSelectionStore`, `useUiStore`, `useSettingsStore`.
- **Persistence**: `tauri-plugin-store` writes `settings.json` to the app data directory (`~/.local/share/de.chaotictrials.sbk-gui/` on Linux).
- **App id**: `de.chaotictrials.sbk-gui`.
- **Translations**: `src/locales/en.json` and `src/locales/de.json`, loaded through `src/i18n.ts`.

### sbk crate

- The dependency comes from crates.io (`sbk = "0.4"` style requirement). Source lives at `../sbk` relative to the project root (`../../sbk` from `src-tauri/`).
- For local changes to sbk, temporarily switch to `sbk = { path = "../../sbk" }`. Never commit the path dependency: CI and release builds do not have `../sbk`.
- Archive reading goes through `sbk::format::{header, frame_dir, index}`, extraction through `sbk::extract`, verification through `sbk::verify`. When the crate's signatures change, the Tauri commands in `src-tauri/src/commands/` are the only callers to update.
- The version shown in the About dialog is the version of the linked crate, not of any `sbk` binary on the user's `PATH`.

### Rust command structure

- Tauri commands live in `src-tauri/src/commands/`, one module per feature (`archive`, `extract`, `extract_here`, `open`, `verify`, `cancel`, `system`). Serializable payloads are in `src-tauri/src/types.rs`, shared state in `archive_state.rs`.
- Shared utilities in `commands/mod.rs`: `prettify_json_file`, `walk_and_prettify`.
- Thread resolution for extraction is the private helper `resolve_threads(threads)` in `commands/extract.rs`: default 0 resolves to `(num_cpus::get() / 2).max(1)`, an explicit value is capped at `num_cpus`.
- `open_file_in_app` uses all cores for single-file opens, unlike batch extraction.
- Long-running commands must report progress through events and honor cancellation through `CancellationState`.

### Settings defaults and limits

| Setting        | Default                                       | Valid range                  |
|----------------|-----------------------------------------------|------------------------------|
| uiScale        | 1.0                                           | 0.75 to 3.0                  |
| prettifyJson   | false                                         | bool                         |
| searchGlobal   | false                                         | bool                         |
| columnWidths   | {name:340, type:60, size:90, modified:150}    | each width at least 50       |
| extractThreads | 0 (auto, half the cores)                      | 0 (auto) or 1 to numCpus     |

Always clamp `uiScale` to [0.75, 3.0] on load and on set. When a setting is added or changed, update this table and the Settings section of `README.md`.

### Intentionally absent features

- **Drag-out (drag-and-drop export)** was removed because a cross-platform implementation was not viable. Do not re-add the `drag` or `tauri-plugin-drag` crates, `gtk`/`gdk`/`gdkx11`, or `fuser`.

## Durable naming and documentation

- Name files, modules, components, stores, hooks, types, functions, and tests after the behavior or domain concept they represent.
- Do not encode implementation chronology, milestones, sequencing, temporary work ownership, or development-session provenance into tracked source code or documentation.
- Do not use numbered implementation-stage names in filenames, symbols, comments, translation keys, or user-visible text.
- Do not mention coding agents, chat sessions, temporary checkpoints, handoffs, or similar development-process details in tracked project content.
- Comments must explain durable intent, non-obvious behavior, invariants, compatibility constraints, or security reasoning. Delete comments that only narrate when or why a developer happened to add the code.
- Documentation describes the current architecture, supported behavior, and known limitations, not the order in which features were built.

## User-facing text

- Every user-visible string goes through i18n. Add each key to both `src/locales/en.json` and `src/locales/de.json` in the same change; no hard-coded UI strings in components.
- Never expose internal engineering references, source-code locations, or planning terminology in dialogs, toasts, or error messages.
- Errors shown to the user must be actionable. Paths, versions, sizes, and checksums stay exact. Errors from the `sbk` crate are passed through as the crate words them; do not paraphrase them into something less precise.

## Language and writing style

- Use US English consistently in source code, identifiers, filenames, comments, documentation, commit messages, and the `en` locale: `behavior`, `color`, `initialize`, `canceled`, `center`.
- Do not alter third-party API names, dependency methods, format field names, quoted upstream text, URLs, hashes, or identifiers whose spelling is defined externally. The `de` locale is German by design.
- Prefer plain technical-software punctuation and concise, natural wording.
- Use straight ASCII quotes (`"` and `'`) and three ASCII periods (`...`) in code, comments, and documentation.
- Avoid em dashes and similar editorial punctuation when a comma, colon, parentheses, or separate sentence reads naturally.
- Avoid marketing-like, overly polished, or AI-characteristic prose. Write like a concise developer tool.

## Rust and API quality

- Prefer typed domain models over loosely related strings and booleans when invalid combinations can otherwise be represented.
- Use `Result` and typed errors for recoverable failures. Tauri commands return `Result<_, String>` at the boundary; convert errors there, not deeper. Do not add production `unwrap`, `expect`, `panic!`, `todo!`, or `dbg!` calls without a compelling invariant and an explicit justification.
- Never index, slice, or allocate from an untrusted length before validating it.
- Keep Tauri's exposed command surface minimal. Register only commands the frontend calls, and keep new capabilities and plugin permissions as narrow as the feature needs.
- Do not weaken a production safety rule to make a test pass.

## TypeScript and UI quality

- Keep `strict` TypeScript. No `any` and no `@ts-ignore` without an explicit justification.
- Keep state in the existing Zustand stores. Do not duplicate archive or selection state in component-local state.
- Style with CSS Modules next to the component. Reuse existing design tokens in `src/styles/`.
- Changes must work at every `uiScale` between 0.75 and 3.0 and keep keyboard navigation working.
- Frontend types that mirror Rust payloads (`src/types.ts`, `src-tauri/src/types.rs`) change together, in the same commit.

## Archive and filesystem safety

- Extraction goes through `sbk::extract`, which rejects path traversal, absolute paths, and Windows path forms. Do not write archive entries to disk through any other route.
- Files extracted for `open_file_in_app` and temporary extractions go to a fresh temporary directory that is cleaned up. Never open an archive entry in place or from a predictable path.
- A checksum mismatch or failed verification is a hard failure; never present the file as successfully extracted.
- Prettify JSON only rewrites files the extraction just produced, never files outside the output directory.
- Cancellation must leave no half-written files that look like complete results.

## Tests and fixtures

- Test names state the behavior or invariant under test. A reader should understand the purpose without consulting project history.
- Fixtures are minimal, deterministic, and reviewable.
- When fixing a bug in testable code, add or strengthen a regression test.

## Validation

Before declaring changes complete, run the checks relevant to the touched code:

```bash
nvm use 24
npx tsc --noEmit
npm run format:check
cd src-tauri && cargo fmt --all --check && cargo clippy --all-targets && cargo check
```

`cargo fmt` and `tsc` are clean today. `cargo clippy` and `format:check` still report findings that predate these rules; a change must not add new ones, and should clear findings in the lines it touches.

For anything that touches the backend commands or the sbk integration, also run the app and exercise the affected flow against at least one real archive, ideally one older and one current format version. A passing compile does not show that open, extract, or verify still work.

If a required manual check cannot run because of an external environment limitation, report the exact blocker. Do not reinterpret an implementation failure as an environment limitation.

## Releases

- The app version lives in four places that must match: `package.json`, the root entry of `package-lock.json`, `src-tauri/Cargo.toml`, and the `sbk-gui` entry of `src-tauri/Cargo.lock`. `tauri.conf.json` carries no version.
- Before a release, confirm the `sbk` dependency is a registry version, not a path.
- Release packaging is defined in `.github/workflows/release.yml`.

## Before merging any change

1. **Documentation**: check whether `README.md` needs an update. Update it if any of these changed:
   - Features, supported platforms, or install steps
   - Settings, defaults, or keyboard and mouse shortcuts
   - Build requirements
2. **Translations**: every new or changed user-visible string exists in both locale files.
3. **Contract changes**: when an `sbk` release changes a function signature or behavior, update the affected commands and confirm the flows that use them.

## Git hygiene

- Keep the working tree understandable and intentional. Do not commit scratch files, temporary checkpoints, generated debugging notes, or agent handoff documents.
- Do not create, rename, or delete branches, rewrite existing commits, force-push, or otherwise alter published history unless the user explicitly asks for that operation.
- Preserve unrelated user changes.
- Commit messages must describe the delivered feature or fix in durable product terms, not implementation chronology or agent activity.
- Write one line and stop. A commit message is its subject: no body, no explanation of the reasoning, no summary of what changed. The diff says what changed and the code's own comments say why.
- A commit produced with the help of an AI model must carry a `Co-Authored-By:` trailer naming that model, after one blank line. This holds for every model and every tool that drives one, including those whose own defaults leave the trailer out: add it without being asked. Name the model and use its vendor's no-reply address, such as `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` or `Co-Authored-By: Codex <codex@openai.com>`.
- That trailer is the only thing that may follow the subject. Never add a session, chat, transcript, or agent link of any kind, in any trailer or footer.
- Before finishing a change, check `git status` and report any intentionally uncommitted files.
- Use Conventional Commit-style subjects where they fit naturally, such as `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`, or `ci:`.
- Do not use implementation-stage numbers, planning references, WIP/checkpoint wording, session provenance, or temporary milestone names in commit subjects or bodies.
- Commit a change as soon as that change is finished, with its tests, its documentation, and the checks relevant to it. Finished work is not carried forward uncommitted to be sorted out later.
- Do not build several changes at once and divide the result into commits afterwards. A commit assembled that way was never verified on its own, and changes that grew together share lines and cannot be separated cleanly.
- Preserve meaningful feature boundaries in history. Do not squash unrelated changes together merely to make the history shorter.
