<p align="center">
  <img src="images/cover.png" alt="WebStorm New Dark for Orca: a TypeScript editor and a terminal in the theme's colors">
</p>

<h1 align="center">WebStorm New Dark (Unofficial) for Orca</h1>

<p align="center">
  The WebStorm New UI "New Dark" colors for <a href="https://www.onorca.dev">Orca</a>: app UI, code highlighting and terminal.
</p>

<p align="center">
  <sub>Unofficial. Not affiliated with or endorsed by JetBrains. WebStorm is a trademark of JetBrains s.r.o.</sub>
</p>

## Install

In Orca, open **Settings → Plugins**, search for **WebStorm New Dark** and install it. Orca switches the app theme and the terminal theme to it right away, and the notice that appears has a **Switch back** button.

## What it contains

- **App theme**: converted from the VS Code theme [WebStorm New UI Theme](https://github.com/eenaree/webstorm-new-ui-theme) by eenaree, with Orca's `tools/import-vscode-theme` from [stablyai/orca-plugins](https://github.com/stablyai/orca-plugins).
- **Adjusted for Orca**: the active tab, segmented controls, borders and secondary buttons use their own colors, because Orca marks these with backgrounds where the VS Code theme uses an underline or the editor color.
- **Terminal theme**: background, text and selection from the theme; ANSI colors from VS Code's default dark palette, which is what VS Code shows with this theme.

## Known differences from VS Code

Orca reads TextMate `tokenColors` only, so the theme's semantic token colors and descendant scope selectors are not included. Some code colors can differ from VS Code.

## License

MIT. The original theme's copyright notice is kept in [LICENSE](LICENSE).
