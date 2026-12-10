# Export and CI

Fail strings for `--build-solutions` and export. Use the prefix and ladder in `SKILL.md`. Scan for the strings below in addition to `references/verify-after-edits.md`.

`--export-release`, `--export-debug`, `--export-pack`, and `--export-patch` imply import and the editor. Run ladder rung 2 first when it applies.

## C# `--build-solutions`

Only after `.cs` edits, and only when `--version` contains `.mono.` and a .NET SDK is installed. See ladder rung 7: a non-mono binary exits 0 and compiles nothing.

```bash
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" --build-solutions --quit
```

`--build-solutions` implies `--editor`, not `--quit`. Without `--quit` the editor stays open. No `.csproj`: exit 0, nothing compiled.

Fail: exit 1 and `Command line option --build-solutions was passed, but the build callback failed. Aborting.`
No project path: exit 1 and `Command line option --build-solutions was passed, but no project is being edited. Aborting.`

## Preset and pack

The preset name must match `export_presets.cfg` exactly, including spaces. Quote it. The output path is relative to the project. The directory must exist. Use `.pck` or `.zip`.

```bash
mkdir -p "$PROJ/build"
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" \
  --export-pack "Preset Name" build/game.pck
"$GODOT" --headless --rendering-driver dummy --path "$PROJ" \
  --export-release "Preset Name" build/game
```

`--export-pack` skips the export-template check. Use it to prove the project packs. `--export-release` writes the preset's binary. `--export-debug` is the same command with `--export-debug`. Both fail with exit 1 when templates are missing or the preset is misconfigured: `Cannot export project with preset "..." due to configuration errors:`, then `Project export for preset "..." failed.`

Pass: exit 0 and the output file exists. `completed with warnings` is still exit 0. A missing output file is a failure even when the exit code is 0.

Fail: exit 1, any of

- `Cannot export project with preset "..." due to configuration errors:`
- `Project export for preset "..." failed.`
- `Invalid export preset name:`
- `Export path "..." doesn't end with a supported extension.`
- missing `export_presets.cfg`
- `Missing export preset name, aborting.`
- `Please provide a valid project path when exporting, aborting.`

## CI order

Follow the `SKILL.md` ladder, including one check per edited file. Stop at the first failure. Do not export after a failed rung.
