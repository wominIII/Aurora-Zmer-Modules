# Aurora Zmer Modules

Community UI patches for [Aurora Viewer](https://github.com/Aurora-Viewer/Aurora-Viewer). Each module will identify the upstream commit it targets so developers can apply one feature at a time.

**Status** — The repository is ready for contributions. No installable patches have been published yet.

## Modules

- [Chat bar](Chat/ChatBar/) — first planned extraction
- [Chat](Chat/) — conversation window, bubbles and translation
- [Nameplates](Nameplate/) — folding name tags
- [Motion](Motion/) — window transitions
- [Context menus](ContextMenu/) — menu reveal effects
- [Sound](Sound/) — interface audio
- [Localization](Localization/) — Simplified Chinese resources

## Publishing a module

Start with the [module template](MODULE.md). Include a patch against a named upstream commit, list dependencies, and test the patch in a clean checkout. Record what you verified and any known limitations. Put sanitized screenshots in [Preview](Preview/).

## License

See [GNU GPL v3](LICENSE). Preserve upstream notices and the licenses of any third-party resources. This is an independent community project.
