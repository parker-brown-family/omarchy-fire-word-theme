# Fire Word

A dark [Omarchy](https://omarchy.org) theme, orange and gold on black. It isn't built yet: this repository holds the idea, a first palette and the list of wallpapers to make.

> Is not my word like as a fire? saith the LORD.
> — Jeremiah 23:29

> Thy word is a lamp unto my feet, and a light unto my path.
> — Psalm 119:105

## The idea

The world is spoken, and the speaking hasn't stopped. Every wall, step and face is a surface of burning writing that runs all the time, the way water runs down a window. Where a flame falls, the writing turns back into the thing it was saying: plaster, wet stone, a red door with a brass handle. Take the flame away and it is writing again. Nothing was lost; it went on without you.

Different lights do different things:

| Light | What it does to the writing |
|---|---|
| Attention | A wide patch turns fully solid. No beam, no source. |
| Fire: a candle, a lamp, a hearth | A smaller circle turns solid and warm, and its edge shivers with the flame. |
| Electricity: a flashlight, a bulb, a screen | Takes away the surface and the writing under it. What is left is flat black. |
| No light | The writing keeps running. |

So the theme is black where nothing is, gold where the Word is written, and coloured only where something is lit.

## Palette

[colors.toml](colors.toml) is a first draft. The ground is the black an electric light leaves. The accent is the gold of the writing. The terminal colours are the surfaces a flame gives back.

| Role | Colour | Where it comes from | Contrast on the background |
|---|---|---|---:|
| background | `#070403` | electric darkness, with a little ember in it | |
| foreground | `#EFDDBF` | parchment by candlelight | 15.3 |
| accent | `#FFBD5C` | the writing, gold | 12.3 |
| bright foreground | `#FFF5DB` | the head of a stream of writing, white-hot | 18.8 |
| red | `#E0533A` | the writing as it dies, and a red door | 5.3 |
| orange | `#F28C28` | embers | 8.3 |
| yellow | `#E8B84A` | mustard plaster | 11.1 |
| green | `#9DB38A` | sage plaster | 9.0 |
| cyan | `#8FB3AE` | wet stone | 9.0 |
| blue | `#8FA9C8` | a pale blue dress | 8.4 |
| magenta | `#D98A8E` | pink plaster | 7.8 |
| brown | `#A0703A` | old brass | 4.7 |

The focused window's border runs gold to ember red; the others stay dark. The window you're working in is the one you're attending to.

## Wallpapers

None yet. Each one is a real-looking scene, half written in fire and half rendered solid where a flame falls on it. The list is in [docs/ideas.md](docs/ideas.md).

Like [Sumi](https://github.com/HANCORE-linux/omarchy-sumi-theme), each still should get a short intro and a loop: the intro shows the writing fall and a flame catch, and the loop keeps the writing running while the lit circle breathes.

## Installation

Not ready to install yet. When it is:

```bash
omarchy theme install https://github.com/parker-brown-family/omarchy-fire-word-theme
```

## Credit

The shape of this repository (a still with an intro and a loop for each scene, the palette table, a clone-and-link install for `hyprland.lua`) follows HANCORE's [Sumi](https://github.com/HANCORE-linux/omarchy-sumi-theme), which is MIT licensed. No files are copied from it.

## License

[MIT](LICENSE) © 2026 Parker Brown
