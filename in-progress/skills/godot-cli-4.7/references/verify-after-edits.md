# Verify after edits

Commands below already include the prefix from `SKILL.md`. Exit 0 is not success. Fail on `SCRIPT ERROR`, `ERROR:`, or `SHADER ERROR`. A warning fails only when that warning's project setting is Error. If `application/run/disable_stderr` is set, scan the `--log-file` instead. A clean stderr is not a pass.

## 1. Version

```bash
"$GODOT" --version
```

## 2. Import

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" --import
```

Fail: `Error importing 'res://...'`. A bad import can still exit 0.

`Main scene's path could not be resolved from UID. Make sure the project is imported first. Aborting.` (exit 1): import, retry the failed command once. The same error on the second run means the edit is wrong.

The first import can take minutes. A killed import leaves `user://.recovery_mode_lock`. Do not pass `--recovery-mode` unless that import crashes.

Does not catch script logic, shader source, C#, or a scene that fails only when instanced.

## 3. GDScript

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" \
  --check-only --script res://path/to/file.gd
```

A relative path is rewritten to `res://`. Also fail on `Can't load script:` and `Failed to load script` (static init can print the latter and exit 0). `--check-only` on a `.cs` file does not parse C#.

Does: load `project.godot`, the UID cache, and `global_script_class_cache.cfg`; parse, analyze, compile, and run static initializers. Does not: instance autoloads, or catch runtime code, `_ready`, node paths, warnings left at Warn, or shader source.

`--check-only` on the checker only parses the checker and exits 0 without loading the other files. Use a normal `--script` to batch:

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" \
  --script res://tools/check_scripts.gd -- res://a.gd res://b.gd
```

```gdscript
extends SceneTree

func _initialize() -> void:
	var failed := false
	for path in OS.get_cmdline_user_args():
		var script: Script = load(path)
		if script == null or script.reload() != OK:
			push_error("Failed to load script: %s" % path)
			failed = true
	quit(1 if failed else 0)
```

`reload()` returns the Error from static init that still leaves the script valid, so `--check-only` would exit 0. `quit()` in `_initialize` is correct here. Do not copy it into `verify.gd`.

## 4. Shaders

There is no shader flag. Loading a `.gdshader` only preprocesses it. `get_rid()` compiles it. `--check-only` never calls `get_rid()`.

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" \
  --script res://tools/check_shader.gd -- res://path/shader.gdshader
```

```gdscript
extends SceneTree

func _initialize() -> void:
	var args := OS.get_cmdline_user_args()
	var shader := load(args[0]) as Shader if args.size() else null
	if shader == null:
		push_error("Failed to load shader")
		quit(1)
		return
	shader.get_rid()
	quit(0)
```

A compiled shader still returns a RID, and `quit(0)` still runs. Also fail on `Shader compilation failed.` This does not prove the Vulkan or OpenGL variants.

Loading a `.gdshaderinc` alone does not compile it. If no shader `#include`s it, write a temporary `.gdshader` with the matching `shader_type` and one `#include`, pass that path, then delete the temporary file.

## 5. Scene and resource

### Scene

Run the game, which loads `application/run/main_scene`. An empty main scene aborts. A `uid://` main scene aborts until import has filled the UID cache.

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" --quit-after 1
```

Run one scene the same way:

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" \
  --quit-after 1 --scene res://path/scene.tscn
```

Loads autoloads, instances the scene, and runs one frame, including `_ready`. Also fail on `Node not found:` and `Failed loading scene:` (missing file, exit 1). `get_node` on a bad path prints `Node not found:`. `get_node_or_null` prints nothing; use rung 6 to prove the path. Does not catch later frames, input, or code that did not run.

### Resource

A `.tres` is not a PackedScene. `--scene` exits 1 with `Failed loading scene:` for a valid resource. Do not use `--scene` on a `.tres`.

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" \
  --script res://tools/check_resource.gd -- res://path/resource.tres
```

```gdscript
extends SceneTree

func _initialize() -> void:
	var args := OS.get_cmdline_user_args()
	var res = load(args[0]) if args.size() else null
	if res == null:
		push_error("Failed to load resource")
		quit(1)
	else:
		quit(0)
```

Parse failures: `res://file.tres:LINE - Parse Error: ...`

## 6. One-shot script

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" \
  --script res://tools/verify.gd -- --scene res://path/scene.tscn
```

User args start at `--` or `++` (`OS.get_cmdline_user_args()`). `--script` replaces the main loop. A positional path before `--` that ends in `.tscn`, `.scn`, `.escn`, `.res`, or `.tres` is still instanced as the current scene. Args after `--` are not.

To write a file, do that in the script and `quit()`. Edit `.gd`, `.tscn`, and `.tres` as text unless Godot has to save the file.

```gdscript
extends SceneTree

func _initialize() -> void:
	var err := ResourceSaver.save(Resource.new(), "res://data/out.tres")
	quit(0 if err == OK else 1)
```

`Can't load the script "..." as it doesn't inherit from SceneTree or MainLoop.` If the script cannot be instantiated, the process exits 1 with no message. Autoloads are created for a `--script` game run, not for `--import`, `--check-only`, or any command that opens the editor. `quit(n)` sets the exit code. `quit()` with no argument is 0. `push_error` without `quit(1)` still exits 0.

Do not check the tree in `_initialize`. `quit()` there returns before the deferred call.

```gdscript
extends SceneTree

func _initialize() -> void:
	var args := OS.get_cmdline_user_args()
	var scene_path := ""
	for i in args.size():
		if args[i] == "--scene" and i + 1 < args.size():
			scene_path = args[i + 1]
	var packed: PackedScene = load(scene_path)
	if packed == null:
		push_error("Failed to load %s" % scene_path)
		quit(1)
		return
	call_deferred("_check", packed.instantiate())

func _check(node: Node) -> void:
	root.add_child(node)
	if node.get_node_or_null("Expected") == null:
		push_error("Node not found: Expected")
		quit(1)
		return
	quit(0)
```

## Do not pass

Skip `--doctool`, `--test`, `--benchmark`, conversion flags, GPU profilers, and movie maker. `-b` / `--breakpoints` only registers breakpoints.
