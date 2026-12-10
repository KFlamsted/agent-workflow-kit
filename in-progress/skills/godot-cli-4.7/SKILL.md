---
name: godot-cli-4.7
description: >-
  Runs the Godot 4.7 editor binary from the shell to import a project, run a
  scene or a tool script, check edits, build C#, and export. Use when invoking
  the Godot CLI, headless Godot, --script, --check-only, --import, --quit-after,
  export presets, or confirming a Godot 4.7 project still runs after a change.
---

# Godot 4.7 CLI

Run a Godot 4.7 project from the editor binary, and use the same commands to check an edit. Edit `.gd`, `.tscn`, and `.tres` as text. Read `references/verify-after-edits.md` before a check. `--build-solutions` failures and export presets are in `references/export-and-ci.md`.

## Binary

Resolve an editor binary from `PATH`, `GODOT4_BIN`, or an explicit path. Godot does not read `GODOT_PATH`. Do not hardcode `/snap/bin/godot-4`. Rung 1 is `"$GODOT" --version`: stdout must start with `4.7` and the process must exit 0.

## Prefix

`PROJ` is the absolute directory that contains `project.godot`. Prefix every project command:

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ"
```

`--headless` sets the display and audio drivers only. Without `--rendering-driver dummy`, headless can still pick Vulkan and the shader rung does not compile. Do not combine `--headless` with `--rendering-driver opengl3`. Always pass `--path`. No `project.godot` in the working directory opens the project manager. `--upwards` is not a flag. A positional path ending in `project.godot` opens the editor.

## Run

A headless game or tool must pass `--quit-after <n>` or call `quit()`. With neither, it never exits. `--quit` is quit-after 1 and, on an editor binary, also waits for import. `--quit-after` does not wait for import.

Run the game (the main scene in `application/run/main_scene`):

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" --quit-after 1
```

Run one scene by adding `--scene res://that-file.tscn`. Never use `--scene` on a `.tres`.

A tool that must be written by Godot (a resource the text format gets wrong, a batch conversion) is a `--script` that extends `SceneTree` or `MainLoop`, saves, and calls `quit(n)`. Do not pass `--check-only` or `--editor`.

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" --script res://tools/job.gd -- <args>
```

A positional path before `--` that ends in `.tscn`, `.scn`, `.escn`, `.res`, or `.tres` is instanced as the current scene. Args after `--` are user args and are not. The body is in `references/verify-after-edits.md`.

## Read the result

Exit 0 is not success. Scan stdout and stderr per `references/verify-after-edits.md`. Unknown flags are ignored, not rejected. Never pass `-d`, `--debug`, or `--remote-debug`: the local debugger reads stdin and hangs. Do not run two Godot processes on the same project at once.

## Ladder

- Run every rung that applies to this edit, in order. Skip the rest.
- Export only to prove a pack or a template export.
- After a pass, run the next applicable rung. Stop on the first failure.

| # | After | Suffix |
| --- | --- | --- |
| 1 | always | `"$GODOT" --version` (no project prefix) |
| 2 | new or changed png, wav, gltf, font; new `class_name`; `uid://`; or missing `.godot` | `--import` |
| 3 | every edited `.gd` | `--check-only --script res://that-file.gd` |
| 4 | every edited `.gdshader` or `.gdshaderinc` | `--script res://tools/check_shader.gd -- res://that-file.gdshader` (not `--check-only`; the checker calls `get_rid()`, a preload only preprocesses). For an include, pass a `.gdshader` that `#include`s it. No `--quiet` |
| 5 | every edited `.tscn` or `.tres`, a script the game runs, or a run of the game | `--quit-after 1` for the main scene. Add `--scene res://that-file.tscn` for one scene. Per `.tres`: `--script res://tools/check_resource.gd -- res://that-file.tres`. Never `--scene` on a `.tres` |
| 6 | node paths, exports, or autoloads a load does not prove | `--script res://tools/verify.gd -- --scene res://path/scene.tscn` |
| 7 | `.cs` edits | `--build-solutions --quit` only when `--version` contains `.mono.` and the .NET SDK is present. Otherwise stop. That skip is not a pass |
| 8 | only to prove a pack or a template export | `--export-pack "Preset Name" build/game.pck` to prove the project packs. `--export-release "Preset Name" build/game` when export templates are installed. `--export-debug` is the same command |
