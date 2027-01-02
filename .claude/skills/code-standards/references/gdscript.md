# GDScript / Godot Standards

Verified: 2027-01-01

| Item | Version | Source |
| --- | --- | --- |
| Godot | 4.8 | https://godotengine.org/releases/4.8/ |
| GDScript style guide | 4.8 | https://docs.godotengine.org/en/4.8/tutorials/scripting/gdscript/gdscript_styleguide.html |
| Static typing | 4.8 | https://docs.godotengine.org/en/4.8/tutorials/scripting/gdscript/static_typing.html |
| Warning system | 4.8 | https://docs.godotengine.org/en/4.8/tutorials/scripting/gdscript/warning_system.html |
| gdtoolkit (`gdlint`) | 4.8.0 (Python 3.11+) | https://pypi.org/project/gdtoolkit/ |

> **gdformat** (also in gdtoolkit) is not used: 4.8.0 rewrites some valid multi-line lambdas
> into code Godot 4.8 rejects ("Unindent doesn't match"). Revisit with the next release.

## Tooling

- Install gdlint into the project's `.venv/` (gitignored; Godot ignores dot folders):

```bash
python -m venv .venv
.venv/bin/python -m pip install gdtoolkit==4.8.0   # Windows: .venv\Scripts\python
```

- `gdlintrc` next to `project.godot` turns off the limits that the style guide does not set:

```yaml
disable: [function-arguments-number, max-file-lines, max-public-methods, max-returns]
excluded_directories: [.git, .godot, .venv, addons]
```

- gdlint cannot parse `a == not b`; write `a != b`.
- Type every variable, parameter and return value, and let Godot enforce it. A warning set to
  `2` is an error, so the script does not load; other warnings show only in the editor.

```ini
[debug]

gdscript/warnings/untyped_declaration=2
```

- Fix warnings. Do not lower a level or add `@warning_ignore` without a stated reason.
- Neither Godot command checks a whole project: `--check-only --script` reports autoloads as
  undeclared, and `--import` exits 0 when scripts do not parse. Run the tests.

## Project Layout

- Third-party code lives in `addons/` and is not edited or linted.
- Commit `*.import` and `*.uid` files; `.godot/` stays out (it also holds export credentials).

## Naming

- File and folder names are `snake_case`, also for assets: exported builds are case-sensitive,
  Windows is not. A script is named after its class (`YAMLParser` in `yaml_parser.gd`).
- Signals are in the past tense: `door_opened`.

## Security Specifics

- **These run code from the data they read.** Never use them on downloads, mods, network data
  or files a player may have received from someone else:
  - `load()` / `ResourceLoader` on `.tres`, `.res`, `.tscn` or `.scn`,
    `ProjectSettings.load_resource_pack()`;
  - `str_to_var()` and `ConfigFile`;
  - `bytes_to_var_with_objects()`, `FileAccess.get_var(true)`, `allow_object_decoding`.
- Use JSON for such data. `JSON.parse_string()` returns `null` for invalid input and every
  number as `float`: check type and range before use, including `is_finite()`.
- **RPCs**: arguments are untrusted input. Keep the default `"authority"`; an `"any_peer"`
  method validates each argument, identifies the caller with
  `multiplayer.get_remote_sender_id()` (never an id sent as an argument) and limits its rate.
  The server decides the game state.
- **Player's own save file**, the one exception to "Reject; do not clean up": a missing or
  out-of-range field may be repaired by a defined migration step or a safe default, so that one
  bad value does not lose the save. Log it and keep the original file. Refuse a file whose
  structure cannot be read. Anything from the network, including a save sent by another player,
  is still rejected.
- A name that becomes part of a path passes `is_valid_filename()` first.
- Everything in the exported PCK can be extracted, also with an encryption key, since the key
  ships in the binary. Secrets stay on a server.

## Testing

- Run tests headless, under a timeout, from a scene that ends with `get_tree().quit(<exit code>)`.
  Fail the run on `SCRIPT ERROR` in the output: Godot reports it and goes on, and a test script
  that does not parse never quits.
- A script error that is only printed during development can crash a release build, which drops
  the null and freed-object checks. `assert()` is not executed there either: never use it to
  validate input or with side effects.
- Free every node that is outside the tree (`free()` or `queue_free()`); `remove_child()` does
  not. A test compares `Node.get_orphan_node_ids().size()` before and after.

## Checklist

- [ ] The headless test run exits 0 with no `SCRIPT ERROR` in its output.
- [ ] No new editor warnings, no new `@warning_ignore`.
- [ ] An exported release build starts and quits without a crash.
