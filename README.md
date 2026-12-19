# Firefox Animated Themes

Two original animated themes for desktop Firefox. No JavaScript, just a manifest and an animated SVG each.

| Theme | Install |
|---|---|
| Saturday Morning Mayhem | [Get it on Firefox Add-ons](https://addons.mozilla.org/firefox/addon/saturday-morning-mayhem/) |
| Crimson Forest | [Get it on Firefox Add-ons](https://addons.mozilla.org/firefox/addon/red-woods-from-above/) |

## Saturday Morning Mayhem

Five faded, original cartoon oddballs take turns behind your tabs, on a one-minute loop:

- a nervous toaster chasing his toast
- two caped pigeons racing shopping trolleys
- a sleepy swamp monster in bunny slippers
- a suspicious pickle detective
- a granny on a rocket armchair

![Mock-up of six moments from the Mayhem loop](previews/mayhem.png)

## Crimson Forest

A slow aerial flight over a crimson forest, with a dark river and drifting mist, under dark translucent toolbars. Its files are in the `red-woods-from-above` folder.

![Two moments from the Crimson Forest artwork](previews/red-woods.png)

The images show the artwork at different moments. They are not Firefox screenshots.

## Try a theme from this repository

1. Download this repository and unzip it.
2. In Firefox, open `about:debugging` and click **This Firefox**.
3. Click **Load Temporary Add-on…** and choose the `manifest.json` in the theme's folder.

A theme loaded this way is removed when Firefox restarts. For a permanent install, use the Firefox Add-ons links above.

## Customise

| Change | File | Setting |
|---|---|---|
| Forest speed | `red-woods-from-above/images/redwoods.svg` | `160s` (higher is slower) |
| Forest toolbar darkness | `red-woods-from-above/manifest.json` | last number in `toolbar` |
| Cartoon strength | `saturday-morning-mayhem/images/mayhem.svg` | `.cast{opacity:.35}` |

Both themes are designed to hold still when the system is set to reduce motion.

## Licence

© 2026 sachu

- **Saturday Morning Mayhem:** [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Crimson Forest:** [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/)