# Editor artwork

- `glass-icons.png`: monochrome atlas built from **Lucide Static 0.468.0**.
- `lucide/`: pinned original SVGs and ISC license, downloaded from the public npm package by `tests/build_editor_assets.py`. Subsequent builds use these local sources.
- `simple-icons/`: Discord brand glyph from Simple Icons 14.0.0, with its CC0 license.
- `executor-logo.png`: transparent Executor brand artwork used by the README and in-game editor.

Rebuild icons with `uv run --with cairosvg --with pillow python tests/build_editor_assets.py`.
Pass `--logo /path/to/logo.png` only when regenerating the brand asset.
