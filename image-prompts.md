# Images for design 5 · Mushak brings the scroll

Ganesha, Mushak, the couple, every street painting on the scroll, the border band, the bell, the rollers and the thread knot are **hand-drawn SVG inside `index.html`**, in the manner of old Gujarati (Western Indian) manuscript painting. No deity or person in this design is AI-generated.

Only three photos come from Google Flow (Nano Banana 3, 9:16, 2K). They were resized to 1080 px wide and compressed into `images/`.

| File | Used for |
|---|---|
| `temple-night.jpg` | The temple backdrop (default scene). The page tints it darker and bluer, and draws the door light itself |
| `ghat-night.jpg` | The Varanasi ghat backdrop (`?scene=ghat`, or `scene: "ghat"` in DATA) |
| `paper-oat.jpg` | The scroll paper. It's a mirrored tile, so it repeats down the scroll without a seam |
| `og-cover.jpg` | WhatsApp / social link preview. Not generated: a screenshot of the page (see below) |

**Flow adds a small four-point sparkle watermark in the bottom-right corner.** On both backdrops it was patched over with nearby stone or water in Python (PIL). Do the same if you regenerate.

## Prompts used

**temple-night.jpg (9:16).** Real photograph at night of a small old stone Hindu temple in a Gujarati village, Nagara style, with a single tall curvilinear carved sandstone shikhara spire, seen straight on from the bottom of its stone steps. The temple's carved dark teak double doors are closed and centred horizontally; the bottom of the doors sits about 58% down the frame. Six wide worn stone steps lead from the doors down to the bottom edge of the frame and fill the lower third; the steps are completely empty. Full moon high in the upper left, deep blue-black night sky with a few faint stars, cool moonlight grazing the carvings, very low light, a thin warm line of light under the closed doors only. The upper right quarter of the sky is empty. No people, no animals, no deity or idol visible, no bells, no lamps, no flowers, no garlands, no flags, no text, no signs, no logos. Long-exposure night photograph on a tripod, natural grain, realistic, not a painting, not CGI, no glow effects.

**ghat-night.jpg (9:16).** Real photograph at night of wide old sandstone ghat steps descending into a calm river at Varanasi, seen from the water's edge looking up the steps. Two or three wooden rowing boats moored in the lower left, the nearest boat's bow resting against the lowest step in the lower-left quarter of the frame. Old multi-storey riverside buildings and one small temple spire silhouetted along the top of the ghat against a deep blue-black night sky, full moon in the upper left. Far away in the background on the right, small and soft, the warm points of an evening aarti. The lower centre of the frame is empty stone steps leading down to the bottom edge. The upper right quarter of the sky is empty. No people near the camera, no animals, no text, no signs, no logos, no flags. Cool moonlight, very low light, calm reflections on the water, long-exposure tripod photograph, natural grain, realistic, not CGI, no glow effects.

**paper-oat.jpg (9:16, then cropped and mirrored).** Flat top-down photograph of a plain sheet of unbleached handmade cotton rag paper filling the entire frame edge to edge, greyish oat colour, visible soft fibres and tiny darker flecks, gentle uneven density, very even soft daylight, no shadows, no vignette. Completely empty: no text, no marks, no stains, no objects, no border, no folds, no torn edges.

## If you regenerate a backdrop

The page places the door light and Mushak's route in **% of the picture**, in `SCENES` near the top of the script:

- `door`: the doorway rectangle (x, y, width, height) where the light opens. Temple only.
- `path`: Mushak's route as `[x, y, size, opacity]` points, from the door (or boat) down to where he sits.
- `bundle`: where the rolled scroll lands.

A new picture with the doors in a different place needs those numbers adjusted.

## Remaking the link preview for a new couple

With a local server running in the repo folder (`python -m http.server 8775`):

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --hide-scrollbars --window-size=1200,630 --virtual-time-budget=6000 --screenshot=og.png "http://localhost:8775/invitation-5-mushak/?lang=en&og"
```

Save `og.png` as `images/og-cover.jpg`, then run `node build-single.js`. The `?og` link shows the finished frame at once: doors lit, Mushak sitting beside the tied scroll, and the line "Bappa read it first."

## Handy links

- `?lang=gu`, `?lang=hi`, `?lang=en`: open in one language (for example, send elders the Gujarati link).
- `?scene=ghat`: the Varanasi ghat version.
- `?demo`: rings the bell, unties the thread, unrolls the whole scroll and rolls it back up by itself, for screen-recording a sales reel. `?demo=120` sets the reading speed in pixels per second (default 70).
- `?og`: the still frame used for the link preview.
