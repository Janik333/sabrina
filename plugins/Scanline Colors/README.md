# Scanline Colors

A GB Studio (4.3+) engine plugin for Game Boy Color that changes palette colors part-way down the screen: smooth vertical gradients or hard color changes at any scanline.

## Events

- **Set Scanline Color**: from screen line *Start Y* (0-143), either fade from the *From* color to the *To* color by *End Y* (Gradient ticked), or switch to the *From* color in one go (Gradient unticked). The color is held until the next change. Setting the same Start Y again replaces that change. Up to 16 changes at once; once all 16 are in use, further Set events are ignored until you Clear some.
- **Clear Scanline Colors**: remove all changes, or only the one starting at a given Start Y. The effect stays on.
- **Enable Scanline Colors**: turn the effect on. Changing scene turns it off again, so enable it in each scene that uses it. Your changes are kept between scenes.
- **Disable Scanline Colors**: turn the effect off and put the scene's own palette colors back. Your changes are kept, so Enable brings them back.

## Project Settings

In **Project Settings > Scanline Colors** choose:

- **Palette color to change**: Color 1 (Lightest) to Color 4 (Darkest). Sprites have no Color 3 in GB Studio, so with Color 3 only background palettes change.
- **Background palette 1-8** and **Sprite palette 1-8**: which palettes are changed (default: background 1-4).

These are fixed when the game is built, which keeps the scanline interrupt as fast as possible, which also allows for more gradents. They apply to the whole game.

## Limits

- Color changes are at least 2 scanlines apart (at most 72 per frame); closer changes are merged.
- Every extra palette ticked in Project Settings adds CPU time to each color change.
- Above the first change the screen uses its From color.

## Compatibility

Requires GB Studio 4.3 (engine 4.3.0-e1).

This plugin replaces GB Studio's `src/core/interrupts.c` with a copy of the 4.3 version that steps aside while the effect is on. **While the effect is enabled**, features that use the scanline interrupt don't work in that scene: parallax scrolling, the cut-off for dialogue/menus drawn over the scene, Logo scene splits, and other scanline plugins. With the effect off they work as normal. Other plugins that also replace `interrupts.c` can't be used together with this one.

## Credits

Based on [Background Gradient FX](https://github.com/pau-tomas/gbs-bg-background-gradient-plugin) by Pau Tomàs (MIT). `engine/src/core/interrupts.c` is based on GB Studio's own file (MIT, Chris Maltby). Released under the MIT License, see `LICENSE`.
