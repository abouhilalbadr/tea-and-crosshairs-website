<p align="center">
  <img src="img/logo.svg" alt="Tea &amp; Crosshairs" width="420">
</p>

<p align="center"><b>The website of Tea &amp; Crosshairs, a cozy sniper game for Windows.</b></p>

<p align="center">
  <a href="https://abouhilalbadr.github.io/tea-and-crosshairs-website/"><b>abouhilalbadr.github.io/tea-and-crosshairs-website</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/abouhilalbadr/tea-and-crosshairs-website/releases/latest"><b>Download for Windows</b></a>
</p>

<p align="center">
  <a href="https://abouhilalbadr.github.io/tea-and-crosshairs-website/">
    <img src="img/hero_L02_MarketSquare.jpg" alt="The Market Square, seen from a rooftop" width="820">
  </a>
</p>

## The game

Pour a cup and take your time. You watch a small town through a scope, wait for the target's still moment, and
take one calm shot. Nothing ever fails: if he gets away, the town settles and his day starts again. Eight chapters,
one new one a day, then a daily contract in a place you know.

| | |
|---|---|
| ![The Harbor Docks](img/hero_L03_HarborDocks.jpg) | ![The Mountain Pass](img/hero_L05_MountainPass.jpg) |
| ![A pigeon flies into the shot](img/moment_pigeon.jpg) | ![A dog runs off with the sausages](img/moment_dog.jpg) |

Every picture and video here is taken from the running game.

## What is on the page

1. **The trailer** (1 min 14 s)
2. **What kind of game it is**: nothing to lose, a town that goes about its day, a little every day
3. **The eight places**, each with its dossier line and the briefing the game itself gives you
4. **A contract in four steps**, with one whole contract on the Harbor Docks, uncut (1 min 32 s)
5. **The odd surprises**: the pigeon, the coin, the hat, the sausages
6. **Under the calm**: ballistics, sound, glint, glass and metal, difficulties, controls
7. **Get the game**: the download button for Windows 10 and 11, with three lines on how to install it

## The download

The game itself is not in this repository's files. The installer is on the
[releases page](https://github.com/abouhilalbadr/tea-and-crosshairs-website/releases/latest) as
`TeaAndCrosshairs-Setup.zip` (246 MB), and the page's button always points at the latest release. To publish a new
version: make a new release with a zip of the same name, and change the version number in `index.html`.

## What is in this repository

| File or folder | What it holds |
|---|---|
| `index.html` | The whole page: its text, its styles, and the few lines of script that enlarge a picture when you click it |
| `img/` | Pictures from the game (1280 px wide; the top one 2400 px) and the logo as SVG |
| `video/` | `trailer.mp4` (68 MB) and `gameplay.mp4` (87 MB), both 1080p |
| `fonts/` | Fredoka SemiBold, Nunito Regular and Bold |
| `favicon.svg`, `favicon.ico` | The Teacup Scope mark for the browser tab |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are |

It is one plain page: no build step, no framework, and nothing is loaded from another site.

## Changing the page

1. Edit `index.html` (or replace a picture in `img/` under the same name).
2. Open `index.html` in a browser to check it.
3. Commit and push to `main`. GitHub Pages puts it online about a minute later.

The colours come from the logo kit and are set once, at the top of the page's styles: paper `#F3E6D0`,
cream `#FFF6E8`, cocoa `#4A3326`, honey tea `#E3A04F`, terracotta `#E07B39`.

## Credits and licence

- People: Quaternius character models (CC0). Cars and boats: Kenney (CC0).
- Trailer music: "First Light Particles" by Yoiyami (CC0).
- Fonts: Fredoka and Nunito, SIL Open Font License.
- The buildings, props, scenery and logo were made for this game.

The game and its pictures, videos, text and logo are not under an open licence: all rights reserved.
