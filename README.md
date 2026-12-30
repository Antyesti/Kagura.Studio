<h1 align="center">Kagura Studio</h1>

<p align="center">
  Design a Discord rank card in your browser. Adjust the crop, tune the colors, and download the card exactly as you see it.
</p>

<p align="center">
  <strong>v1.2.0</strong> &nbsp;·&nbsp; Works offline &nbsp;·&nbsp; No sign-in &nbsp;·&nbsp; Transparent PNG
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="#colors-and-transparency">Colors</a> &nbsp;·&nbsp;
  <a href="#downloads">Downloads</a> &nbsp;·&nbsp;
  <a href="#github-pages">GitHub Pages</a>
</p>

---

## Quick start

Open `index.html` in a modern browser. If you downloaded the standalone edition, open `Kagura-Studio.html` instead. Both editions include the font, icons, and editor in one file.

1. **Design** · Choose **Change image** or drop a background onto the preview. Select **Position image**, zoom in, and drag until the crop looks right. Choose **Set position**.
2. **Profile** · Upload an avatar, adjust its crop, and optionally add a transparent frame. Replace **Kagura** and **@kagura** with your own details. Clear the birthday field to hide it.
3. **Stats** · Choose **Chat and voice**, **Chat only**, **Voice only**, or **Overall**. Enter your activity, level, current XP, and XP goal.
4. **Download PNG** · Save the finished card at full resolution, regardless of preview zoom.

> [!IMPORTANT]
> Your images and card edits stay in the current tab. Download your work before refreshing or closing it. The browser may remember recent colors. The sample birthday changes on each page load.

## Colors and transparency

Select a swatch to open the color picker. Adjust hue, brightness, saturation, and opacity, or paste a hex code. The **copy icon** beside each color copies the code with its transparency intact.

| Setting | What it changes | Where it works |
| --- | --- | --- |
| Accent color | The base behind the image or the tint over it | Editor, PNG, and bot |
| Icon color | Card icons | Editor, PNG, and bot |
| Text color | Text and labels | Editor, PNG, and bot |
| XP bar color | The filled part of each progress bar | Editor, PNG, and bot |
| More colors | Numbers, XP track, panel fill, and panel border | Editor and PNG only |

Kagura Studio runs independently of Discord. To use a supported color in the bot, copy its code and paste it into the corresponding custom color field. Profile details, stats, and colors do not sync automatically.

### Fade or Overlay?

**Fade** keeps the image visible at the top and gradually replaces it with the accent color. **Overlay** keeps the image underneath a tint that gets stronger toward the bottom. Switching modes preserves your crop.

| Accent code | Result at the bottom of the fade |
| --- | --- |
| `#FFFFFF00` | Fully transparent |
| `#FFFFFF80` | White at about 50% opacity |
| `#FFFFFF` | Solid white |

Use the **checkerboard** button to inspect transparent areas against different surfaces. The preview surface never appears in the saved PNG.

## Downloads

| Action | PNG dimensions | What you get |
| --- | ---: | --- |
| **Download PNG** | 1400 × 1120 | Finished card with transparent margins and a clear gap around the avatar |
| **Design → Download crop** | 1340 × 960 | Rectangular background with your framing, before tint, fade, text, or masks |
| **Profile → Download crop** | 250 × 250 | Square avatar before the circular mask and frame |

> [!TIP]
> To reuse a crop, upload the exported PNG into the same slot and leave image zoom at **100%**. This preserves the framing without applying the crop twice.

## Editing tips

- **Image formats** · Use PNG, JPEG, WebP, or AVIF. PNG works well for transparent avatar frames.
- **Positioning** · If a direction is unavailable, zoom the image above 100% to make room to move it. The zoom controls above the preview only change your view.
- **Max Level** · Fill the XP bar and hide the XP inputs. Uncheck it to restore the previous values. Overall stats are entered separately.
- **Color sampling** · Use the eyedropper to sample a color. If the browser lacks a system eyedropper, pick a pixel on the card.

| Action | Windows and Linux | macOS |
| --- | --- | --- |
| Undo | <kbd>Ctrl</kbd> + <kbd>Z</kbd> | <kbd>⌘</kbd> + <kbd>Z</kbd> |
| Redo | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> |
| Cancel positioning | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

## GitHub Pages

The standalone editor is a static website. It needs no build step, backend, database, or bot token.

1. Place `index.html` and `Readme.md` at the root of the repository. If you have `Kagura-Studio.html`, rename it to `index.html` first.
2. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the branch containing the files, choose **/(root)**, and click **Save**.
4. After deployment, open the site URL shown in **Settings → Pages**.

[GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Third-party credits

Kagura Studio uses [Outfit](https://github.com/Outfitio/Outfit-Fonts) under the SIL Open Font License 1.1 and [Lucide](https://lucide.dev/license) under the ISC license, with MIT-licensed icons derived from Feather. The standalone HTML includes the copyright and license notices for these assets. Keep them with the file when redistributing it.
