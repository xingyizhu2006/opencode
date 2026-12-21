## Repository Map

- Bun monorepo (`packageManager: bun@1.4.4`), workspaces are `packages/*`, `packages/plugins/*`, `packages/data/*`, and `services/*`.
- Runtime dependency direction: `packages/schema` → `packages/core` and `packages/protocol` → `packages/server`. Client runtime code may depend on Schema and Protocol but never Core or Server; `sdk` composes Client, Core, and Server.
- `packages/core` owns domain behavior, Effect services, and SQLite persistence. `packages/protocol` owns public HttpApi/OpenAPI contracts. `packages/server` owns HTTP handlers/runtime composition. `packages/client` holds generated TypeScript clients.
- `packages/cli` is the V2 CLI and service lifecycle; `packages/tui` is the terminal UI; `packages/ui` is the shared GUI component package; `packages/plugin` is the plugin API; `packages/cli-rs` is the Rust CLI.
- `packages/ai` (`@opencode/ai`) and `packages/ai-rs` (`opencode-ai`) must stay in sync; read both `AGENTS.md` files when touching either.
- `packages/desktop` is a self-contained Rust/Rune Cargo workspace (native desktop app, WebGPU browser app, Windows installer, shared crates) with its own `Cargo.toml`, `Cargo.lock`, `ARCHITECTURE.md`, and `AGENTS.md`.
- Before changing a package, read the nearest `AGENTS.md` (notably `core`, `schema`, `protocol`, `client`, `cli`, `tui`, `ui`, `plugin`, `ai`, `ai-rs`, `cli-rs`, `desktop`, `process-daemon`).

## Development Commands

- Install at repo root with `bun install`. Run the V2 CLI/TUI from source with `bun dev [directory]`; `bun run dev:desktop` launches the desktop app; `bun run dev:site` runs the website.
- Tests cannot run from the repository root (`bunfig.toml` intentionally points the Bun test root at `do-not-run-tests-from-root`). Run from the affected package directory: `bun run test` runs the package suite; `bun test test/some-file.test.ts` runs one file.
- Before writing or changing tests, read `.opencode/skills/unit-tests/SKILL.md` (Bun tests) or `.opencode/skills/tui-tests/SKILL.md` (OpenTUI renderer tests).
- After changing public Protocol or Server `HttpApi`, regenerate both sides and never edit generated files by hand:
  - `cd packages/protocol && bun run generate` updates `openapi.json` (and core API skill).
  - `cd packages/client && bun run generate` updates TypeScript clients and `packages/cli-rs` API files; it needs `rustfmt`.
  - `bun run check:generated` in either package verifies the generated outputs.
- The repo does not use Changesets. Do not add `.changeset` files; releases follow the existing GitHub workflows.

## Verification

- During focused iteration, do not run compile checks ("cargo check", clippy, `bun typecheck`) or guardrail scripts; use the build/run that produces what you are looking at. Run checks and guardrails once when preparing a PR.
- Root `bun run check` runs `lint` then `typecheck`. CI runs `bun run lint` followed by `bun run typecheck:tsc` (CI uses the official TypeScript compiler; local `typecheck` uses `bun check`).
- When local `bun check` and `bun run typecheck:tsc` disagree, `tsc` is the source of truth; reproduce with `bun run typecheck:tsc` from the package or root. `bun check` writes no declarations, so declaration-emit errors (TS5088/TS2883) appear only under `tsc`.
- For focused iteration run `bun typecheck` from the affected package directory (never raw `tsc` for normal local checks).
- Changing files in `packages/ui` also requires `bun run lint:changed`; root `bun run check` does not run it, while CI runs `bun run lint:changed HEAD^1` and fails on anti-slop warnings.
- The Husky pre-push hook first runs `bun run lint:changed --committed`, then `bun run check`, and checks the Bun version against `packageManager`.

## Desktop (OpenCode Rune)

- Always run Cargo and Rune scripts with the working directory set to `packages/desktop` (for example `cd packages/desktop && cargo run -p opencode-desktop` or `cd packages/desktop && pwsh scripts/guardrails.ps1`). Never pass `--manifest-path packages/desktop/Cargo.toml` from the monorepo root.
- Read `packages/desktop/AGENTS.md` before editing there. It owns the architecture, state-machine, motion, memory, Rust, and guardrail rules.
- Desktop is application code only and has no automated tests by policy. Verify changes by building/running the app (fixture or story), checking with `cargo check -p opencode-desktop` / `cargo check -p session-view --examples`, and running `scripts/guardrails.ps1` (Windows) or `scripts/guardrails.sh` before a PR. If `pwsh` is not installed, use `powershell -ExecutionPolicy Bypass -File scripts/guardrails.ps1`.
- Compiling `packages/cli` (`bun run build` / `bun run build:node`) embeds the Rune Web bundle from `packages/desktop/target/web`: build it first with `cd packages/desktop && pwsh scripts/web.ps1 -NoServe`, set `OPENCODE_WEB_DIR` to a prebuilt bundle, or pass `--skip-web-ui` (for example `bun run script/build.ts --single --skip-web-ui`) for a headless CLI build.

## Live TUI Testing

- Run `bun run dev:live` from a development worktree to test its TUI against the currently elected `opencode` background server and live sessions.
- Pass a directory after the script when needed, for example `bun run dev:live /path/to/project`.
- The script discovers the server with `opencode service status`, injects its private local credential from `opencode service get password`, and uses the `dev` TUI storage channel so tabs and other client-local state match the installed client.
- Prefer `dev:live` over plain `bun run dev` for this workflow. An implicit managed-service connection may replace the live server when the worktree client version differs; explicit `--server` warns and continues without replacing it.

## TUI Stories

- When a user asks for a TUI story, add a fixture-driven story under `packages/tui/src/feature-plugins/system/storybook` and register it in `index.tsx`.
- Render the real production component rather than a visual copy. Keep submissions and other side effects local to the story so it is safe to explore repeatedly.
- Expose the meaningful state dimensions through story keybindings and list them in `StoryFooter`; include a reset command when combinations can leave the fixture in a confusing state.
- Run a specific story with `OPENCODE_STORY=<story-id> bun run dev:live` from the development worktree, and exercise narrow and wide terminal sizes when layout is relevant.

## TUI Theme Tokens

- Choose theme tokens by semantic role, not by current color. Do not use raw `theme.hue` values or borrow an unrelated semantic token to achieve a preferred appearance.
- Use `text.feedback` and `background.feedback` only for outcome or status feedback (errors, warnings, success, informational messages). Use `formfield` states for form-control text, ordinals, and selection markers, and `action` states for actions.
- If the theme lacks a token for the required semantic role, extend the theme schema, defaults, resolution, and types with that role before using it in a component. Do not repurpose the nearest-looking existing token.
- When changing the public theme token surface, verify built-in light and dark defaults and the custom-theme fallback path in addition to the affected TUI component.

## Branch Names

Use a short branch name of at most three words, separated by hyphens. Do not use slashes or type prefixes such as `feat/` or `fix/`. Examples: `session-recovery`, `fix-scroll-state`, `regenerate-sdk`.

## Commits and PR Titles

Use conventional commit-style messages and PR titles: `type(scope): summary`.

Valid types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`. Scopes are optional and must be a single `[a-zA-Z0-9-]+` package or area name (for example `core`, `opencode`, `tui`, `desktop`, `ui`, `sdk`, `plugin`). Do not use comma-separated or multi-package scopes such as `feat(tui,desktop):`; pick the primary package or omit the scope.

Examples: `fix(tui): simplify thinking toggle styling`, `docs: update contributing guide`, `chore(sdk): regenerate types`.

## Pull Requests

- Before opening or updating a PR, load the `pull-request` skill in `.opencode/skills/pull-request`.
- Always use `.github/pull_request_template.md` verbatim, keeping all five required `###` headings (`### Issue for this PR`, `### Type of change`, `### What does this PR do?`, `### How did you verify your code works?`, `### Checklist`), checking at least one `Type of change` box and both `Checklist` boxes. Keep the write-up brief.
- `fix`, `chore`, and `test` PRs must reference an existing issue (`Closes #<number>` or `Fixes #<number>`) under `### Issue for this PR`; `feat`, `docs`, and `refactor` PRs are exempt.
- Base branches and worktrees on `origin/dev`, target PRs at `dev`, and diff against `origin/dev` unless told otherwise. The default branch is `dev`.
- Keep each PR focused on one logical change. Split large or multi-feature diffs before opening; review automation closes oversized multi-feature PRs.
- For UI changes, include before/after screenshots or a short recording when practical.
- GitHub limits users without upstream write access to a small number of concurrent open PRs; if PR creation fails with a `CreatePullRequest` permissions error, check whether that limit has been reached.

## Style Guide

### General Principles

- Keep things in one function unless composable or reusable. Do not extract single-use helpers preemptively; inline when a value is used once.
- Validate unknown values once at the boundary that owns them. Pass typed values inward instead of repeating `typeof`/property checks; do not defensively revalidate values already guaranteed by a schema, constructor, or internal type.
- Before adding complexity for a speculative race or security edge case, explain the concrete failure mode, likelihood, and complexity cost to the user and get buy-in. Do not silently expand scope for theoretical robustness.
- Avoid `try`/`catch` where possible and avoid `any`. Use Bun APIs when possible (such as `Bun.file()`).
- Rely on type inference; add explicit annotations/interfaces only for exports or clarity.
- Prefer functional array methods (`flatMap`, `filter`, `map`) over loops; use type guards on filters to preserve inference.
- In `src/config`, follow the existing self-export pattern at the top of the file (for example `export * as Config from "./config.js"`) when adding a config module.
- In Effect generators, bind services to named variables before calling methods. Do not use nested service yields such as `yield* (yield* Foo.Service).bar()`.
- Prefer `const` over `let`; use ternaries or early returns instead of reassignment. Avoid `else`; prefer early returns.
- When a function has several validation branches or supporting details, make the main function read as the happy path and move supporting details into small helpers below it. Keep helpers close to their code.
- Do not return `Effect` from helpers unless they actually perform effectful work; synchronous parsing, validation, and option building stay synchronous.
- Prefer Effect schema helpers such as `Schema.UnknownFromJsonString` and `Schema.decodeUnknownOption` over manual `JSON.parse` inside `Effect.try` when parsing untrusted JSON.
- Add comments for non-obvious constraints and surprising behavior, not obvious assignments or control flow.

### Destructuring & Imports

- Avoid unnecessary destructuring; use dot notation (`obj.a`, not `const { a } = obj`) to preserve context.
- Never alias imports (`import { foo as bar }`), never use star imports (`import * as Foo`), and never use type-position `import("...")` references. If a namespace-style value is needed, import the module's own exported namespace by name (for example `import { Project } from "@opencode/core/project"`, then `Project.ID`). An aliased type import is a last resort only when two imports genuinely collide.
- Prefer dynamic imports for heavy modules needed only on selected paths, especially startup-sensitive entrypoints. Destructure dynamic import bindings near the top of the narrowest scope that needs them; avoid inline `await import(...).then(...)` chains and keep branch-specific imports inside their branch.

### Schema Definitions (Drizzle)

Use snake_case field names so column names do not need string overrides: `id`, `project_id`, `created_at` (not `projectID`, `createdAt` with explicit column strings).

### Experimental API

- An experimental endpoint lives at `/api/experimental/<group>/...`, its OpenAPI identifier is `experimental.<group>.<method>`, and it lands in the SDK as `client.experimental.<group>.<method>`. Its description says "Experimental: may change without compatibility guarantees."
- `packages/protocol/test/experimental-identifiers.test.ts` enforces the path and identifier match in both directions; the SDK namespace follows from the path.
- An experimental field or parameter on a stable endpoint goes under an `experimental` key (`experimental.<name>`), the same way config does (`config.experimental.*`).
- New endpoints and new default behaviors start experimental.
- To graduate one, move the route out of `/api/experimental`, drop the `experimental.` prefix, and note it in `CHANGELOG.md`.
- Experimental HTTP routes change without aliases: rename or remove the route, then update the callers.
- A breaking move of shipped SDK or plugin API (including moving it under `experimental`) keeps the old path and type names as deprecated aliases of the new ones until the next minor, each marked `@deprecated` with the replacement and "Removed in the next minor". Generated SDK moves get them from the codegen (`compile(..., { aliases: true })` in `packages/client/script/generate.ts`), not by hand.
- Experimental plugin hooks are named `experimental.*` (`experimental.ws.handshake`).

### Feature Flags

- When opening a PR, decide whether the change needs a flag: new user-visible behavior, risky core changes, and anything not ready to release get one; fixes, refactors, docs, and tests do not.
- Gate risky behavior, or behavior that lands over several PRs, with a key and description in `packages/schema/src/config/flag.ts`, and read it with `Flag.enabled("<key>")` from `@opencode/core/flag`.
- Flags default to on in local and dev builds and off in releases, except `optInOnly` flags (such as `todo`), which require an explicit `OPENCODE_FLAGS=<key>` or `experimental.<key>: true` in every build.
- Say in the PR body which flag guards the change. The reserved switches `OPENCODE_FLAGS=all` and `experimental.all_flags: true` skip opt-in-only flags; use `all,-<key>` or `experimental.<key>: false` to opt out within the respective source.
- Ship a feature by deleting its flag and the checks that read it.

## Testing

- Avoid mocks as much as possible; do not use `globalThis.*` unless it is the only option.
- Test actual implementation; do not duplicate logic into tests.
- Tests cannot run from the repo root; run from package directories such as `packages/core`.
- Before writing or changing tests, read the matching skill in `.opencode/skills`: `unit-tests` (bun test) or `tui-tests` (OpenTUI renderer tests). They cover what has made tests slow or flaky in CI.

## Plugin Loading

- Plugins load asynchronously. Server handlers never wait for them (`Plugin.awaitActivation`), never retry until something appears, and never turn slow plugins into a timeout or 503. This applies to reads and actions such as `generate.*`, `rpc.call`, `vcs.init`, and `websearch.query`.
- The server answers with what is loaded now: lists may be empty or partial on a cold Location, and an action whose model, provider, or RPC has not loaded yet fails with not-found. That is expected; do not fix it by waiting on the server.
- Clients are responsible for ensuring what they need is loaded before they call. Long-lived clients refresh on the matching `*.updated` event (`model.updated`, `agent.updated`, `skill.updated`, `integration.updated`, `plugin.updated`, ...). One-shot clients (CLI commands, ACP, SDK callers) wait on their side, for example by polling `plugin.list` or the entry they need. See `packages/cli/src/services/plugin-startup.ts`.
- Running already-registered hooks and waiting for their result is fine (for example `hooks.trigger("session", "http.request", ...)`). Do not wait for plugins to load first: if the plugin that adds a hook has not loaded yet, the call runs without that hook.

## Session Core

- Keep durable events minimal: record irreducible new facts and do not repeat state derivable by folding ordered aggregate history. Enrich projections and read models with previous or derived state when consumers need self-contained views.
- Keep durable prompt admission separate from model execution. `Session.prompt(...)` publishes `session.inbox.enqueued`, whose projection inserts one durable `session_inbox` row, before scheduling advisory `SessionExecution.wake(sessionID)` unless `resume: false` requests admit-only behavior. Delivery publishes `session.inbox.delivered`; its projection consumes the inbox row and inserts the visible message in the same transaction. `session_inbox` stores only unconsumed work.
- Reusing a Session ID adopts the existing Session. Reusing a user or synthetic inbox item ID is idempotent when Session and type match: the first admission wins and the retried payload, metadata, and delivery mode are ignored, whether the item is still pending or already delivered (reconciled from the projected message without retained enqueue history). Cross-Session or cross-type reuse fails. Control items keep their operation-specific conflict behavior.
- Keep `SessionExecution` process-global and Session-ID based. Its local implementation owns the process-local Session coordinator and discovers placement through `SessionStore` plus `LocationServiceMap.get(session.location)` only when a drain starts; no layer should take a Session ID. Interruption targets the active process-local ownership chain for that Session; interruption of a known but idle or locally unowned Session is a no-op, while the public API rejects an unknown Session.
- Keep `SessionRunner`, model resolution, tool registry, permissions, and filesystem Location-scoped. Omitted `Location.workspaceID` means implicit-local placement; explicit workspace identity remains reserved for future placement semantics.
- Each step is one explicit `llm.stream` call that continues from reloaded history. Do not add an in-memory tool loop.
- Keep local Session drains process-local until clustering is implemented. `SessionRunCoordinator` joins explicit same-Session resumes, coalesces prompt wakeups, and allows different Sessions to run concurrently. A write-ahead execution claim marks a process-local busy period for restart recovery: terminal completion, failure, or user interruption releases it, while shutdown interruption and process death preserve it. Startup recovery resumes claimed Sessions with durable per-execution attempt accounting. Running subagent Jobs own recovery of the children they represent. The claim is a recovery marker, not clustered ownership, fencing, or an exactly-once guarantee.
- Keep delivery vocabulary explicit. Prompts steer by default. At safe step boundaries, steered compaction takes priority up to the first steered move control; other steers retain enqueue order. At an idle boundary, steers take priority; otherwise exactly one queued item delivers before the runner reevaluates continuation. Inbox items may be cancelled or changed between queue and steer before delivery. Promoting new user input resets the selected agent's step allowance; a batch of steers resets it once.
- One step is one logical LLM call; its durable record covers only the model-visible span. Do not write "provider turn", and do not use bare "turn" for a single call: "turn" is reserved for the future assistant-turn unit containing all steps from prompt promotion until the session would go idle.
- Keep event replay ownership separate from clustered Session execution ownership.
