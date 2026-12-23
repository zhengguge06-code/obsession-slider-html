# Obsession Slider HTML

Download a working `obsession-slider.html` and open it offline. If Google AI Mode gave you a static image of an obsession slider, these examples give you an interactive version. Drag from **0% Disgust** to **100% Really Obsessed** to animate the card and reveal its note. Each file includes its own drawing code and controls. There are no external scripts, images, fonts, or dependencies to install.

## Files

| File | Exact size | What it shows |
| --- | ---: | --- |
| [obsession-slider.html](./obsession-slider.html) | 144,249 bytes | A Classic crush scene with two free illustrated characters and a note at 100%. |
| [letter-reveal-slider.html](./letter-reveal-slider.html) | 144,283 bytes | A Classic letter card that shows `?` before revealing `M` and a note at 100%. |

Both files were exported with Obsession Animation’s free **Download Offline HTML** tool. The letter example enables `mysteryLock` in its exported configuration. Both passed offline Playwright Chromium checks at 1440 × 900 and 390 × 680 with zero browser console errors, page errors, and external requests. The checks covered canvas animation, slider interaction, and the 100% note reveal.

## Quick start

1. Download the HTML file you want from GitHub using **Download raw file**, or download this repository as a ZIP and extract it.
2. On a computer, double-click the saved file to open it in a browser. Drag the slider, drag across the card, or try **Play Auto-Glide**.
3. On iPhone, save the file to **Files**. If the share menu offers **Open in Safari**, use it. If Files only shows a static preview, open a hosted copy of the file in Safari.

To embed a demo, upload the file to Neocities, GitHub Pages, or another static host. On Carrd, paste the iframe into an Embed element. On Neocities or GitHub Pages, paste it into your page’s HTML. Replace the example URL with your hosted file’s URL.

```html
<iframe
  src="https://your-site.example/obsession-slider.html"
  title="Interactive obsession slider"
  width="640"
  height="400"
  style="width:100%;max-width:640px;border:0"
  loading="lazy"
></iframe>
```

For the square letter demo, change the URL to `letter-reveal-slider.html` and use `height="550"` to leave room for the note and controls.

## Customize the HTML

Open either file in a text editor and find `OBSESSION_CONFIG` just below the opening `<script>` tag. Change these fields in the existing object, save the file, and reload it in your browser.

```js
const OBSESSION_CONFIG = {
  // Keep the other fields from the exported file.
  subjectName: "Jamie",
  accentColor: "#be185d",
  secretNote: "Okay fine, you make my day.",
  stages: [
    "Disgust", "Neutral", "OK", "Alright",
    "Love", "Love Sick", "Obsession", "Really Obsessed"
  ],
};
```

Keep eight stage labels in order. In the letter example, change `letter` from `"M"` to any A–Z initial and keep `mysteryLock: true` to hide it until 100%. The letter and note are readable in the HTML source, so use them for playful surprises.

To design a new card visually, follow the [HTML Widget guide](https://obsessionanimation.co/html-widget) and choose **Share → Download Offline HTML**. The download is free in Classic, TikTok Doodle, Manga Ink, and Pastel Sketch with a Circle or None photo frame. The [Letter Reveal maker](https://obsessionanimation.co/obsession-animation-letter) lets you choose an A–Z initial and add a 100% Secret Note for free.

## Choose a tool

| Tool | What it does | Cost and privacy |
| --- | --- | --- |
| Standalone Offline HTML | Runs the Classic slider or A–Z letter example from one file. | Free, with no internet or account required after download. |
| [Online Slider Studio](https://obsessionanimation.co/) | Customize a 0–100% slider with eight stages from 62 to 196 BPM, nine styles (four free and five PRO), and [3,591 starting combinations](https://obsessionanimation.co/styles). | Unlimited free 720p video and PNG exports with a small watermark in the four base styles with Circle or None, no sign-up. Optional $4.99 one-time Lifetime PRO includes watermark-free 1080p HD, all nine styles, seven PRO HD characters, and white sticker exports. |
| [Local Face Maker](https://obsessionanimation.co/face) | Animate your own photos in the browser. | Photo processing runs entirely on your device with zero uploads. |
| [Cloud AI Photo Video](https://obsessionanimation.co/ai-photo-video) | Upload two photos to create four AI-redrawn expressions and a 16-second 1080p video. | Up to two free watermarked four-expression previews per day without sign-up. One-time video packs start at $5.99. Uploaded originals are automatically deleted within 24 hours. |

Obsession Animation is an independent, fan-made project with no affiliation with Google, Gemini, or TikTok.

[MIT License](./LICENSE)
