# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Kotlin/Android reference (`references/kotlin.md`): ktlint 2.0 for formatting and lint, Android Lint with warnings as errors, Android security rules. detekt is deferred until 2.0 is stable.
- `check-file.sh` formats and lints `.kt`/`.kts` with ktlint; CI sets up Java 17, validates the Gradle wrapper, installs a pinned, signature-verified ktlint and runs `./gradlew lint` for Android projects.
- GDScript/Godot reference (`references/gdscript.md`) for Godot 4.8. A player's own save file may be repaired by a migration step or a safe default; network input is still rejected.
- `check-file.sh` lints `.gd` files outside `addons/` with gdlint; CI installs a pinned gdtoolkit when `project.godot` exists. No formatter: gdformat 4.8.0 turns some valid multi-line lambdas into code Godot rejects.
- CI installs a pinned golangci-lint (v2.16.0) when a `.golangci.*` config exists, so the Go lint is enforced instead of only warned about.
- Core rules for HTML structure (`<body>` holds only `<header>`, `<main>`, an optional `<aside>` and `<footer>`, or a single framework root `<div id>` holding them) and for Windows as a target platform; `.gitattributes` normalizes line endings.
- `.gitignore` entries for Gradle/Kotlin and for project-scoped tool binaries in `.tools/`.
- Suggested methods rule: a method the user suggests is checked against current sources before implementing; a clearly better one is proposed with its trade-off and the user decides.
- Legacy code rule: ask once per project whether to modernize outdated code first or make only the requested change; the answer is recorded as `Legacy code:` in `CLAUDE.md`.
- Test-first rule: write the failing test before the implementation.
- No silent failures rule: errors are never discarded, and a test must be able to fail.
- `performance-audit` skill (`/performance-audit`): measures existing code at a stated load, tries each fix on a scratch copy and reports findings by gain against effort. It changes no code.
- Security findings rule: a reported vulnerability shows how an attacker would use it; otherwise it is called hardening.
- Instruction files rule: `CLAUDE.md` holds only what is project-specific, not visible in the code and prevents a mistake; no separate `AGENTS.md`.
- `Tests: none` line in `CLAUDE.md` for projects that are verified by running them, such as a game.
- Rules that a script can check are now checks, not only text: CI fails on commits that are not Conventional Commits (bot commits are skipped), CI warns when source files change without a test change, and the hook checks that `<body>` in `.html` files holds only the page outline, plus `<script>` and modal containers (`<template>`, `<dialog>`).

### Fixed

- Contradictions between rules: home directories come from the platform API instead of `$HOME` (projects target Windows); the PHP reference no longer allows building shell command strings with `escapeshellarg()`; the HTML output rule forbids unsanitized, not all, user HTML; errors and risks are exempt from the 5-line summary limit.
- The Python setup without uv installs the `dev` dependency group (`--group dev`); the old `.[dev]` extra was not defined in the example `pyproject.toml`.
- The ESLint example and the JavaScript reference agree on object types: both use the preset default, `interface`.
- `session-start.sh` installs npm dependencies with `npm ci`, as the JavaScript reference says, so the committed lockfile is not rewritten.
- CI reads the PHP version from `.php-version` or `composer.json` instead of always using 8.5.

### Changed

- `CLAUDE.md`, the skill and the references no longer repeat each other: each rule lives in one file. The "English repository" rule is in `CLAUDE.md`, all coding rules are in the skill, and references hold only what is specific to their language.
- A reference overrides a core rule where it is more specific.
- Rules that differed from official standards now follow them: naming follows each language's guide, with Action-Object as the default for functions that perform an action; TypeScript object types are `interface`s; Expo routes live in `src/app/`; the Flutter and Go layouts match the official guides; secrets come from a secret store before env vars; certificate pinning is no longer advised; Rust tests may use `unwrap()`; EAS CLI runs through `npx`; conflicting Tailwind classes are avoided instead of merged.
- `STANDARDS.md` lists the sources of the Core Rules.
- The code-block rule moved to Response Format in `CLAUDE.md`; test-first now sits in the skill workflow with the other coding rules.
- References leave out sections that would only repeat the core rules.
- The skill states what done means (acceptance criteria) instead of a step-by-step workflow; the Hook Contract section and the `command -v` instruction were removed.
- Instruction files (`CLAUDE.md`, `SKILL.md`, `references/*.md`) trimmed to project decisions and facts the model cannot know; rules the model already knows or that a tool enforces were removed.
- Shared rules now live once in the `code-standards` skill; `CLAUDE.md` points to it.
- Response Format no longer forbids raising risks or a clearly better approach; it only rules out unrequested out-of-scope features and next-steps lists.
