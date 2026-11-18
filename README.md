# BUTACA · landing

Landing page for BUTACA, which builds cinema websites (listings, online ticket sales, an admin panel, custom design and hosting) with a "see the view from your seat" 3D seat picker built in. It's one continuous, scroll-driven shot: scroll moves the camera.

Static site: `index.html`, `css/`, `js/`, `assets/`. No build step, no server code.

## Run locally

Any static server that supports HTTP range requests works (video seeking needs them):

```bash
npx serve .
```

Then open `http://localhost:3000`. Add `?debug` to see the measured screen rect, the silhouette head line and the current time. Add `?frames` to force the mobile key-frame fallback.

Deploy the folder as-is to Netlify, Vercel, GitHub Pages, S3 or similar.

## Assets

The originals stay untouched at the repo root (`clip-original.mp4`, `logo-silla-original.jpg`). Everything derived lives in `assets/`.

Scrub encodes (all-intra `-g 1`, so every frame is a keyframe and seeks are instant; no audio):

```bash
ffmpeg -i clip-original.mp4 -vf scale=1280:-2 -c:v libx264 -g 1 -crf 23 -an -movflags +faststart assets/clip-butaca.mp4
```

```bash
ffmpeg -i clip-original.mp4 -vf scale=960:-2 -c:v libx264 -g 1 -crf 23 -an -movflags +faststart assets/clip-butaca-mobile.mp4
```

Image sequence (the default picture: every frame as WebP, drawn on a canvas and blended with the next one):

```bash
mkdir -p assets/seq/d assets/seq/m
ffmpeg -i clip-original.mp4 -vf scale=1280:-2 -c:v libwebp -quality 62 -compression_level 6 assets/seq/d/%03d.webp
ffmpeg -i clip-original.mp4 -vf "crop=810:1080:555:0" -c:v libwebp -quality 55 -compression_level 6 assets/seq/m/%03d.webp
```

The phone sequence is a full-resolution vertical crop (x 555–1365 of the 1920×1080 frame), used on portrait screens up to 3:4. It is drawn where it sits inside the full frame, so `data-seq-mobile-crop` must match the ffmpeg crop. Wider screens use the desktop sequence. If the frame count or rate changes, update `data-seq-count` and `data-seq-fps` on the `<canvas>` in `index.html`. Weight: about 3.8 MB on desktop and 3.2 MB on phones.

Posters and fallback frames (frame indices 0, 47, 95, 142, 190, 238 of 239):

```bash
ffmpeg -i clip-original.mp4 -vf "select=eq(n\,0)" -frames:v 1 -q:v 3 assets/poster-01.jpg
```

```bash
ffmpeg -i clip-original.mp4 -vf "select=eq(n\,238)" -frames:v 1 -q:v 3 assets/poster-02.jpg
```

```bash
for i in 1 2 3 4 5 6; do n=$(( (i-1)*238/5 )); ffmpeg -i clip-original.mp4 -vf "select=eq(n\,$n),scale=960:-2" -frames:v 1 -q:v 4 assets/frames/f$i.jpg; done
```

Logo: `assets/logo-silla.png` (512 px, transparent) was keyed from the original with a soft color-distance matte against the #101012 background, then un-premultiplied so the edges don't halo. It was checked on dark and white backgrounds. `logo-silla-96.png`, `favicon.ico`, `favicon-16/32.png` and `apple-touch-icon.png` are generated from it.

## Retiming the film

Everything lives at the top of `js/main.js`.

- **`BEATS`**: every time is in *video seconds*. Each beat has `in`, `out`, `fade` and `stagger` (extra delay per `.rv` child, in DOM order). `scrim` is a list of `[second, opacity]` keyframes for the darkening layer behind copy. `countUp` sets when the stat numbers run.
- **`HOLD`** (0.12): the last 12 % of the film's scroll keeps the video parked on its last frame. Times past the clip's end (~9.96 s) fall into the hold, so the whole timeline runs to ~11.3 s. The sheet holds until `vista.out` (10.75 s), then `fadeOut` takes the stage to black so the next section reads as the next scene.
- **Snap:** when scrolling stops inside the film (160 ms idle, no finger or scrollbar held), `initSnap()` glides to the nearest resting point. There is one point per scene, in the middle of its fully visible window, plus the top of the next section, so the stage never rests mid-transition or on the black hand-off. It leans toward the scroll direction: past 25 % of the gap it moves on. Below the film, scrolling is free. The points are derived from `BEATS`, so retiming moves them too.
- Film length is `.film { height: 500vh }` (350vh under 768 px) in `css/styles.css`.

## Tuning the title over the red screen

- **`SCREEN`** holds the red screen's bounding box, measured from the source frames as `[time, x0 %, x1 %, y0 %, y1 %]` of the 1920×1080 frame, every 0.5 s from 0 to 4 s:

  | t (s) | x | y |
  |---|---|---|
  | 0 | 27.0–73.0 % | 19.4–63.5 % |
  | 1 | 26.2–73.8 % | 18.3–63.9 % |
  | 2 | 24.7–75.3 % | 15.7–64.3 % |
  | 3 | 22.3–77.8 % | 11.3–64.8 % |
  | 4 | 18.0–82.0 % | 4.1–65.6 % |

- JS interpolates the rect for the current time, maps it into `object-fit: cover` viewport pixels, and writes `--sx/--sy/--sw/--sh`. It also writes the title variables `--tx`, `--title-top`, `--title-s` and `--sub-top`. The title moves by transform only, so there is no layout shift.
- The title aims for 88 % of the screen width, capped so the title and subtitle stay above **`HEAD_Y`** (47.5 % of frame height, the top of the silhouette's head). On narrow phones it is capped at 92 % of the viewport width.
- **`PIN`** places the "H14 · tu butaca" marker over the seat in the last shot.

## How the engine works

- The stage is sticky inside a tall `.film` section, which is the pin. A GSAP tween with ScrollTrigger (`scrub: 0.5`) drives a virtual time `T`. Lenis smooths wheel scrolling.
- **Picture (seq mode, default):** the 239 frames in `assets/seq/` load coarse to fine (every 32nd frame first, then the gaps), so any scroll position has a near frame early. Each render draws the frame for `T` on a canvas and blends the next one over it by the fractional part. That keeps a 24 fps clip fluid at any scroll speed, with no seek latency. The poster stays up until the first frame is drawn.
- **Video mode** (`?video`, or if the sequence fails to load): the MP4 source is set from JS (mobile file under 768 px), and a ticker loop seeks `video.currentTime` toward `T`, never stacking seeks.
- **Fallbacks:**
  - In video mode on phones, if the median seek takes over 160 ms, or the video errors, it switches to the six key frames with crossfade and push-in scale.
  - If the CDN scripts fail, a native scroll and rAF driver takes over.
  - With `prefers-reduced-motion` or no JS, there's no pinning: poster frames with stacked text.

## Placeholders to replace before launch

- Contact: `hola@butaca.example`, `+54 9 11 0000-0000`, legal links (`#`).
- The cartelera in the "Cómo trabajamos" panel card is illustrative.
- The stats in the sheet are marked "Valores de demo".
- The demo form is front-end only. Hook `initForm()` in `js/main.js` to your CRM or form endpoint.
- `og:image` is relative. Make it an absolute URL once there's a domain.

## Screenshots

`docs/screens/`: 1440×900 (`d-*`) and 390×844 (`m-*`) at timeline seconds 0, 1.5, 3, 5, 7, 9, 10.4 (sheet holding) and 11.3 (faded to black), plus the post-film sections. `debug-*` show the measured screen rect.

## Pilot metrics simulation

`docs/simulacion/simulacion.py` is a Monte Carlo model (100,000 scenarios, seed 2026). Its numbers were shown on the page until the site moved to selling full cinema websites; they are no longer displayed. Every assumption is a range written at the top of the script: how many buyers open the 3D view, how much seat-map drop-off and how many location complaints come from not knowing the view, and how much seeing the difference lifts premium upgrades. It reports the median and the p10–p90 range; the last run is in `docs/simulacion/resultados.json`.

```bash
python3 docs/simulacion/simulacion.py
```

These are estimates, not results.
