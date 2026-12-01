# Animated ASCII Portrait (web app fork)

Open the link, upload a photo, get a living portrait made of ASCII characters. Static site, no server,
no build step, no account. **The photo never leaves the browser.**

## Demo

![The built-in Mona Lisa sample as a living ASCII portrait](assets/demo.gif)

| True colour, classic | Matrix green | True colour, braille |
| --- | --- | --- |
| ![Dark theme, classic character set](assets/screenshot-dark.png) | ![Matrix green colour mode](assets/screenshot-matrix.png) | ![Braille character set](assets/screenshot-braille.png) |

Based on [aiwithaarzoo/animated-ASCII-portrait](https://github.com/aiwithaarzoo/animated-ASCII-portrait) (MIT).
Original copyright notice and licence are kept in `LICENSE`.

## What this fork adds
- **Auto face detection** (MediaPipe Face Landmarker, in the browser): eyes and chin are found on upload, so blinking and eye-tracking work with no clicking. If no face is found, use **Set eyes** (the old click setup). The library and model are vendored in this repo (`vendor/`, `assets/models/`), so no third-party CDN is needed; CDN URLs are kept only as a fallback.
- **Built-in sample portrait**: the page opens straight to a living Mona Lisa (public domain) on the first visit, before any upload.
- **Colour modes**: true colour, matrix green, amber, mono. **Character sets**: classic, blocks, braille, binary, or your own text.
- **Export**: Save PNG, and Record (up to 15 s WebM, MP4 where the browser supports it).
- **Phone friendly**: compact toolbar, finer characters on small screens, **Tilt** button (tilt the phone and the eyes follow).
- Toolbar with theme, replay and photo picker; shortcuts from the original still work (C, D, T, S, R).

## Deploy free (GitHub Pages)
Settings -> Pages -> Source: **Deploy from a branch**, branch `main`, folder `/ (root)`. Share the Pages URL.
Visitors upload their own photo; nothing is stored. Any static host also works (Netlify, Cloudflare Pages, Vercel).

## Limits
- Face detection downloads its engine (~13 MB of wasm + model, served by this repo, cached by the browser) the first time a photo is uploaded. The model runs locally; the photo is not sent anywhere.
- Video export depends on the browser (MediaRecorder). iOS Safari is the least predictable; test it.
- Works best on one front-facing face with a plain or light background.

---

# Original README
# ✨ Animated ASCII Portrait

Turn any photo into a **living portrait made of glowing ASCII characters**: it breathes,
blinks, follows your cursor with its eyes, and its hair blows in the wind, strand by strand.

Plain HTML + CSS + JavaScript on a `<canvas>`. No libraries, no build step, no install, no
server, and **your photo never leaves your computer**.

Original project by [@aiwithaarzoo](https://github.com/aiwithaarzoo/animated-ASCII-portrait).

---

## 1. Try it in 30 seconds

1. Download this repo (**Code → Download ZIP**, then unzip) or `git clone` it.
2. Double-click **`index.html`** to open it in Chrome, Edge, Firefox or Safari.
3. Click **Choose a photo** (or drop a photo onto the page).
4. Press **`C`**, then click **the eye on the left of the screen**, **the eye on the right**, and
   **the bottom of the chin**. Blinking and eye-tracking switch on.

That's the whole portrait, live in your browser. Read on to make it permanent and fine-tune it.

## 2. Make it permanent (so it opens straight to your portrait)

Browsers can't read the pixels of a local image file on their own, so a tiny script bakes
your photo into a file the page can load. It needs [Node.js](https://nodejs.org) (no packages).

1. Copy your photo into this folder, e.g. `my-photo.jpg`.
2. In a terminal, in this folder, run:
   ```bash
   node tools/embed-photo.js my-photo.jpg
   ```
   This creates **`my-portrait.js`** (your photo + settings).
3. Open `index.html`, press **`C`** and click your eyes and chin. The page shows a block of
   `eyes: … face: …` settings (it's also copied to your clipboard).
4. Open `my-portrait.js` in any text editor and replace the `eyes` and `face` lines at the top
   with that block. Save and reload the page.

> 🔒 `my-portrait.js` and photo files are listed in `.gitignore`, so they are **never committed**.
> Your photo stays private even if you push this repo to GitHub.

## 3. Fine-tune it (optional)

All settings live at the top of `my-portrait.js` (or `portrait.js`). Positions are fractions of
the photo: `x` 0 = left edge → 1 = right edge, `y` 0 = top → 1 = bottom.
Press **`D`** to see every setting drawn as green shapes over your photo.

| Setting | What it does | Example |
|---|---|---|
| `eyes` | Eye centres and sizes, for blinking and gaze | set by pressing `C` |
| `face` | Face oval; dark areas outside it are treated as hair | set by pressing `C` |
| `wind` | Direction the hair blows: `x: 1` right, `x: -1` left, `y: -0.2` slightly up | `{ x: 1, y: -0.2 }` |
| `body` | Dark clothing areas, so they breathe instead of blowing like hair | `[[[0.05,0.88],[0.2,0.87],[0.25,1],[0.05,1]]]` |
| `hand` | Outline of a visible hand (polygon) | `[[0.23,0.55],[0.28,0.45],…]` |
| `fingers` | Each finger as a line from knuckle to fingertip | `[[[0.23,0.55],[0.26,0.49],[0.29,0.46]], …]` |

To find coordinates for `body`, `hand` and `fingers`: open your photo in any image viewer that
shows the cursor position, and divide by the photo's width/height. Or guess, press `D`, adjust.
Leave them as `[]` if you don't need them.

In `animated-ascii.js` you can also change:

| Constant | Default | Effect |
|---|---|---|
| `CHAR_SIZE` | `9.5` | Character height in px. Lower = more detail, higher = chunkier |
| `RAMP` | `" .:-~=+*?!7%8@0"` | Characters from lightest to densest |
| `REVEAL_SECONDS` | `3.4` | Length of the opening reveal |

## Tips for the best result

- **Background:** a plain white/light backdrop or a cut-out PNG with transparency works best.
  The background is removed automatically, and loose flyaway hairs over it are kept as faint strokes.
- **Lighting:** an evenly lit face with a clear contrast against the hair.
- **Framing:** head and shoulders, face roughly in the upper middle. Landscape or portrait both work.
- **Size:** around 700–1200 px wide is plenty; bigger photos just make `my-portrait.js` larger.

## Controls

| Do this | What happens |
|---|---|
| Move the mouse | Gentle ripples and a soft spotlight follow the cursor; the eyes follow you |
| Click / tap | A ripple spreads through the portrait |
| `C` | Set-up: click eyes and chin |
| `D` | Show the photo and all settings as green shapes |
| `T` | Switch between dark (colour on black) and paper (colour ink on white) |
| `S` | Save the current frame as a PNG |
| `R` | Replay the reveal |
| Drop a photo | Load a different photo instantly |

## What's alive

- **Cinematic, borderless scene**: fills the window, fades in from black, starts close on the
  eyes and pulls back; the portrait's edges feather into a drifting ASCII backdrop with a beam
  of light, vignette, film grain and a soft glow
- **Decoding reveal**: characters scramble, then settle, from the face outwards
- **Breathing**: the lower body rises, widens slightly and sways
- **Hair in the wind**: only some strands catch the wind (plus loose flyaways), pushed in the
  `wind` direction and settling back, like real hair
- **Flyaway hairs**: thin strands over the background drawn as faint `- / | \ ~` strokes
- **Blinking** and **eyes that follow** your cursor
- **Fingers**: each finger gets a bright core, a dark gap from its neighbour and a glint
- **Shimmer**, dust, cursor ripples and click ripples; respects "reduce motion"

## Share your portrait

- **Privately:** zip the folder (including `my-portrait.js`) and send it. The receiver just
  double-clicks `index.html`.
- **As a public web page (GitHub Pages):** only if you're happy for your photo to be public,
  delete the `my-portrait.js` line from `.gitignore`, commit it, push to GitHub, then go to
  *Settings → Pages* and deploy from the main branch.

## Files

| File | What it is |
|---|---|
| `index.html` | The page |
| `style.css` | Layout, welcome screen and messages |
| `animated-ascii.js` | Everything else: photo → characters, animation, interaction (commented) |
| `portrait.js` | Default settings, no photo (safe to commit) |
| `my-portrait.js` | *Created by you*: your photo + settings (git-ignored) |
| `tools/embed-photo.js` | Bakes a photo into `my-portrait.js` |

## How it works

1. The photo is drawn onto a tiny hidden canvas, one pixel per character.
2. Each pixel's brightness (with a local-contrast boost) picks a bold character from
   ` .:-~=+*?!7%8@0`: hair becomes light strokes, skin becomes solid `8 @ 0`. Each character
   takes the photo's own colour, and a blurred copy on top makes it glow.
3. The background (transparent, or white connected to the photo's edge) is removed, and the
   characters near the edge fade out over ~60px so there's no visible border.
4. Every frame, each character gets small offsets for breathing, hair, cursor and ripples; eye
   characters are swapped to move the pupils and close the lids.

## License

[MIT](LICENSE): free to use, change and share.
