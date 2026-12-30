<h1 align="center">Kagura Studio</h1>

<p align="center">
  Design a Discord rank card in your browser. Preview your Chat and Voice ranks, customize the colors, and export a transparent PNG.
</p>

<p align="center">
  <strong>v1.3.0 · Petal Crown</strong> &nbsp;·&nbsp; Works offline &nbsp;·&nbsp; No sign-in
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="#rank-pills">Rank pills</a> &nbsp;·&nbsp;
  <a href="#colors-and-transparency">Colors</a> &nbsp;·&nbsp;
  <a href="#discord-settings">Discord settings</a> &nbsp;·&nbsp;
  <a href="#downloads">Downloads</a>
</p>

---

## Quick start

Open `index.html` or the standalone `Kagura-Studio-Rank-Pills.html` in a modern browser. Each file includes the editor, font, and icons.

1. **Design** · Drop a background onto the preview or choose **Change image**. Use **Position image** to zoom and drag, then select **Set position**. Choose a card theme and blend mode.
2. **Profile** · Upload an avatar and enter your display name, username, and birthday. Use **Show birthday** and **Show avatar decoration** to hide either detail without removing it.
3. **Stats** · Choose **Chat and voice**, **Chat only**, **Voice only**, or **Overall**. Enter your activity, level, current XP, and XP goal. Chat and Voice each have their own rank field.
4. **Download PNG** · Save the finished card at full resolution, regardless of preview zoom.

> [!IMPORTANT]
> Download your work before closing or refreshing the tab. Your images and edits stay in the current tab. Your browser may remember recent colors. The sample birthday changes on each page load.

## Rank pills

A rank pill shows your leaderboard position beside **Chat Level** or **Voice Level**. The number at the right of each panel is your level. **Overall** shows a single combined panel without a rank pill.

| Rank entered in Stats | Appearance |
| --- | --- |
| Blank or `0` | Gray **Unranked** pill |
| `1`, `2`, or `3` | Gold, silver, or bronze, respectively |
| `4` or greater | Follows the XP bar color by default, or uses your custom pill color |

To try a custom color, set **Chat rank** to `8` and **Voice rank** to `1`. Choose **Design → Card theme → Custom Colors**, then open **More colors → Rank pill**. The Chat pill changes while the Voice pill stays gold. Select **Use XP bar** to link the pill color back to the bar.

## Colors and transparency

Choose **Auto** to sample the background, falling back to the avatar. For a preset palette, choose **Deep Purple**, **Midnight**, **Sakura**, or **Paper**. Choose **Custom Colors** to edit individual swatches.

| Custom Colors | What it changes |
| --- | --- |
| Accent color | The background gradient and overlay tint |
| Icon color | The birthday, chat, and microphone icons |
| Text color | Username, birthday, panel headings, and labels. The display name adapts to the background. |
| Numbers | Levels, activity values, and XP values |
| XP bar color | The filled part of each progress bar |

Expand **More colors** for four additional card settings.

| More colors | What it changes |
| --- | --- |
| XP track | The track behind each XP bar |
| Panel fill | The background inside the stats panels |
| Panel border | The outline around each panel |
| Rank pill | The pill background for ranks starting at #4, shared by Chat and Voice |

Select a swatch to adjust hue, saturation, brightness, and opacity. You can also paste a six-digit or eight-digit hex code. The **copy icon** beside a color preserves its opacity.

### Fade or Overlay?

**Fade** gradually reveals the background gradient beneath the image. **Overlay** applies a tint that gets stronger toward the bottom. Switching modes preserves your crop.

| Accent code | Opacity at the bottom in Fade mode |
| --- | --- |
| `#FFFFFF00` | Fully transparent |
| `#FFFFFF80` | About 50% opaque |
| `#FFFFFF` | Fully opaque |

Use the **checkerboard** button to inspect transparency against different surfaces. The preview surface never appears in the saved PNG.

## Discord settings

Studio runs independently of Discord. The bot uses your actual leaderboard positions and activity. Changing the preview does not update your Discord profile.

1. Run `/rankcard set` and select **Custom Colors**.
2. Open **Edit Custom Colors** and paste the codes for Accent, Icon, Text, Numbers, and XP Bar.
3. Open **Edit Panel & Track Colors** and paste the codes for XP Track, Panel Fill, Panel Border, and Rank Pill. Leave **Rank Pill** blank to follow the XP bar.
4. Choose your blend mode and visibility settings, then select **Confirm & Save**. Run `/rank` to check the result.

> [!NOTE]
> If the bot has no **Rank Pill** field, it still uses the XP bar color. Saving an independent pill color requires the updated `rank_card.py`.

## Downloads

| Action | PNG dimensions | What you get |
| --- | ---: | --- |
| **Download PNG** | 1400 × 1120 | Finished card with transparent margins and a clear gap around the avatar |
| **Design → Download crop** | 1340 × 960 | Rectangular background with your framing, before tint, fade, text, or masks |
| **Profile → Download crop** | 250 × 250 | Square avatar before the circular mask and frame |

> [!TIP]
> Use `/rankcard bg` to upload your background crop to the bot. To reuse a crop in Studio, upload the exported PNG into the same slot and leave image zoom at **100%**. This preserves the framing without applying the crop twice.

## Editing tips

- **Image formats** · Use PNG, APNG, JPEG, WebP, AVIF, or GIF. Animated images use the first frame. The exported PNG is static.
- **Positioning** · If a direction is unavailable, zoom the image above 100% to make room to move it. The zoom controls above the preview only change your view.
- **Max Level** · Fill the XP bar and hide the XP inputs. Uncheck it to restore the previous values. Overall stats are entered separately.
- **Color sampling** · Use the eyedropper to sample a color. If the browser lacks a system eyedropper, pick a pixel on the card.

| Action | Windows and Linux | macOS |
| --- | --- | --- |
| Undo | <kbd>Ctrl</kbd> + <kbd>Z</kbd> | <kbd>⌘</kbd> + <kbd>Z</kbd> |
| Redo | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> |
| Cancel positioning | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

## Third-party credits

Kagura Studio uses [Outfit](https://github.com/Outfitio/Outfit-Fonts) under the SIL Open Font License 1.1 and [Lucide](https://lucide.dev/license) under the ISC license, with MIT-licensed icons derived from Feather. The standalone HTML includes the copyright and license notices for these assets. Keep them with the file when redistributing it.
