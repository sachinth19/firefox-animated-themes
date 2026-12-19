# Firefox Animated Themes

Two original animated themes for desktop Firefox. No JavaScript, just a manifest and an animated SVG each.

## Red Woods From Above

A slow aerial flight over a crimson forest, under dark translucent toolbars.

![Two moments from the Red Woods artwork](previews/red-woods.png)

## Saturday Morning Mayhem

A faded cast of original cartoon oddballs taking turns behind your tabs, on a one-minute loop.

![Mock-up of six moments from the Mayhem loop](previews/mayhem.png)

The images show the artwork at different moments. They are not Firefox screenshots.

## Try a theme

1. Download this repository and unzip it.
2. In Firefox, open `about:debugging` and click **This Firefox**.
3. Click **Load Temporary Add-on…** and choose the `manifest.json` in the theme's folder.

The theme is removed when Firefox restarts. A permanent install needs a version signed by addons.mozilla.org.

## Customise

| Change | File | Setting |
|---|---|---|
| Forest speed | `red-woods-from-above/images/redwoods.svg` | `160s` (higher is slower) |
| Forest toolbar darkness | `red-woods-from-above/manifest.json` | last number in `toolbar` |
| Cartoon strength | `saturday-morning-mayhem/images/mayhem.svg` | `.cast{opacity:.35}` |

Both themes hold still when the system is set to reduce motion.

## Licence

The themes and their artwork are released under the [MIT License](LICENSE).
