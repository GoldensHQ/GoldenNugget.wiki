# Presets and portability

Presets save tweak choices for later use. Use **Settings → Presets** to save, load, import, export, or delete them. The **Manage** button on Home opens a quick preset list; double-click a row to apply a preset.

## Export formats

- **JSON** saves preset settings only. File references can point to files that exist only on the original computer.
- **Portable preset (.gnpreset)** includes referenced template packages and icon images, so it can be moved to another computer. PosterBoard wallpapers are excluded and should be imported separately as .tendies files.

Choose **Export** or **Partial Export**, then select the desired format in the save dialog. Import accepts both formats and saves the preset without activating it. If a name already exists, a numbered suffix is added.

## CLI examples

```sh
python nugget_cli.py preset list --json
python nugget_cli.py preset export "My Preset" --portable --out my-preset.gnpreset
python nugget_cli.py preset import my-preset.gnpreset --name "Imported Preset"
```

A portable archive is integrity-checked during import. Integrity checks detect corruption; they do not prove who published it. [Format details](https://github.com/GoldenNugget-Team/GoldenNugget/blob/main/docs/PORTABLE_AND_DIAGNOSTICS.md).