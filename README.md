# WebStorm New Dark (Unofficial) for Orca

An [Orca](https://www.onorca.dev) theme plugin with the colors of the WebStorm New UI "New Dark" theme: app UI, code highlighting and terminal.

> Unofficial. Not affiliated with or endorsed by JetBrains. WebStorm is a trademark of JetBrains s.r.o.

## Install

```sh
orca plugin install supungbab/orca-webstorm-new-dark-theme
```

Then choose **WebStorm New Dark** under Settings → Appearance, for both the app theme and the terminal theme.

## What it contains

- **App theme**: converted from the VS Code theme [WebStorm New UI Theme](https://github.com/eenaree/webstorm-new-ui-theme) by eenaree, with Orca's `tools/import-vscode-theme` from [stablyai/orca-plugins](https://github.com/stablyai/orca-plugins).
- **Adjusted for Orca**: the active tab, segmented controls, borders and secondary buttons use their own colors, because Orca marks these with backgrounds where the VS Code theme uses an underline or the editor color.
- **Terminal theme**: background, text and selection from the theme; ANSI colors from VS Code's default dark palette, which is what VS Code shows with this theme.

For terminal colors that match VS Code exactly, search Orca's settings for **Color Contrast** and set it to Custom 4.5 (VS Code's default).

## Known differences from VS Code

Orca reads TextMate `tokenColors` only, so the theme's semantic token colors and descendant scope selectors are not included. Some code colors can differ from VS Code.

## License

MIT. The original theme's copyright notice is kept in [LICENSE](LICENSE).
