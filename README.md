<p align="center">
  <img src="images/cover.png" alt="WebStorm New UI Theme for Orca: a TypeScript editor and a terminal, split between New Dark and New Light">
</p>

<h1 align="center">WebStorm New UI Theme (Unofficial) for Orca</h1>

<p align="center">
  The WebStorm New UI "New Dark" and "New Light" colors for <a href="https://www.onorca.dev">Orca</a>: app UI, code highlighting and terminal.
</p>

<p align="center">
  <sub>Unofficial. Not affiliated with or endorsed by JetBrains. WebStorm is a trademark of JetBrains s.r.o.</sub>
</p>

## Install

In Orca, open **Settings → Plugins**, search for **WebStorm New UI Theme** and install it. Orca sets WebStorm New Dark for dark mode and WebStorm New Light for light mode, for both the app and the terminal, and the notice that appears has a **Switch back** button.

If you installed an earlier version that had only New Dark, the update adds **WebStorm New Light** to the light mode theme list in Orca's appearance settings.

## What it contains

- **App themes**: New Dark and New Light, converted from the VS Code theme [WebStorm New UI Theme](https://github.com/eenaree/webstorm-new-ui-theme) by eenaree, with Orca's `tools/import-vscode-theme` from [stablyai/orca-plugins](https://github.com/stablyai/orca-plugins).
- **Adjusted for Orca**: the active tab, segmented controls, borders and secondary buttons use their own colors, because Orca marks these with backgrounds where the VS Code theme uses an underline or the editor color. Button blue is slightly darker so that white button text passes Orca's contrast check.
- **Terminal themes**: background, text and selection from each theme; ANSI colors from VS Code's default dark and light palettes, which is what VS Code shows with these themes.

## Known differences from VS Code

Orca reads TextMate `tokenColors` only, so the themes' semantic token colors and descendant scope selectors are not included. Some code colors can differ from VS Code.

## License

MIT. The original theme's copyright notice is kept in [LICENSE](LICENSE).
