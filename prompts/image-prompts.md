# Header image prompts

A test set of prompts: one header scene for each case. Each image replaces the hand-drawn scene at the top of a case page.

## How to use

- **Size:** wide, about 2.9:1. Generate at 1536 × 528 (or the nearest your model allows, such as 1536 × 640) and crop.
- **Keep the left 45% dark and plain.** The case title sits there. The subject goes in the right half.
- **Phones show only the right third** of the image, under the title. Keep the main subject in the right third and in the lower half, so it still reads behind the text.
- **Save as** `images/headers/<slug>.webp` (or .jpg), under about 200 KB. The slug is the folder name under `cases/`, and it's listed with each prompt below.
- **Clue images:** leave the exhibits as drawings. They carry exact numbers, times and labels, and image models garble those.

## Shared style (add to every prompt)

> 35mm film photograph, 1980s–90s, rural Ontario, night, shot from a distance, moody, muted colours, natural film grain, slight halation around lights, no people, no readable text, no logos, wide composition, subject in the right third of the frame, left 45% dark empty night sky

**Negative prompt** (if your model takes one): `text, letters, words, signage text, logo, watermark, people, faces, cartoon, illustration, oversaturated, HDR, modern cars`

The headers show only places. Nothing in them should hint at who did it.

---

### 01 · The Teviot Inn · `teviot`
A remote two-storey country inn in deep winter, snow-covered roof, a few warm-lit windows, a long snowy slope behind it, fresh untouched snow in front, clear starry sky.

### 02 · Closing Night · `closing-night`
A small-town brick theatre at night after a show, its marquee lit but blank, wet pavement reflecting the lights, a stage door down the side alley with a single bulb.

### 03 · The Westbury Hoard · `westbury-hoard`
A small stone town museum at night, a single lit window at the back, a gravel lane behind it, an old-fashioned alarm bell box on the wall, late autumn.

### 04 · The Kittiwake Light · `kittiwake-light`
A white wooden lighthouse on a rocky point in a Maritime fishing village at night, the beam sweeping over dark water, fishing sheds and a wharf in the foreground, low tide.

### 05 · Night Owl · `night-owl`
A small-town radio station on a hill in a snowstorm at night, a single tall transmitter mast with red lights, one lit studio window, a small shack at the base of the mast.

### 06 · The Birch Lane File · `birch-lane`
A modest 1980s bungalow on a quiet street at night, porch light on, a kitchen window glowing, birch trees, a station wagon in the driveway, early winter.

### 07 · The Escarpment Road · `escarpment-road`
A winding road down a limestone escarpment at dusk, guardrails, a small-town hall with a parking lot at the top, long shadows, late autumn.

### 08 · The Night Train · `night-train`
A 1980s passenger train with stainless steel sleeping cars stopped at a small rural station at night in winter, warm windows, steam and snow, a single platform lamp.

### 09 · The Setter · `the-setter`
An old stone university building at night, ivy, one lit office window high up, a quiet quad with bare trees, early spring.

### 10 · Fiddler's Rapids · `fiddlers-rapids`
A northern Ontario lake at dusk in summer, pine trees, two canoes pulled up on a granite shore, a campfire glow at a campsite, white rapids visible far down the river.

### 11 · The Hymn Board · `hymn-board`
A small stone Presbyterian church in a village at night, a round lit window over the front doors, a town hall clock tower behind, slushy March street, one streetlamp.

### 12 · The Stats Lady · `stats-lady`
A small-town hockey arena at night with a curved roof, a lit entrance, a snowy parking lot with a few pickups, and far off across town a faint orange glow and smoke in the sky.

### 13 · The Last Reel · `last-reel`
A 1980s rural drive-in theatre at night in summer, a huge white screen lit by a projector beam from a small booth, silhouettes of parked cars, speaker posts, stars.

### 14 · Jackpot Night · `jackpot-night`
A small brick parish hall beside a church at night in November, arched windows glowing yellow, a gravel parking lot with old cars, a plain sandwich-board sign out front (no text).

### 15 · The Spring Bonspiel · `spring-bonspiel`
A long, low 1980s curling club building beside a frozen lake at night in March, one lit lounge window, a single car in a snowy lot, a pickup truck by a back door, bare trees.

### 16 · Lock Thirty-Two · `lock-thirty-two`
A small canal lock at dusk in summer, wooden lock gates and still water, a white lockmaster's hut with one lit window, pine trees, a small aluminum rental boat tied below the gates.

### 17 · Seventy-Three · `seventy-three`
A farmhouse at night in late October with a tall steel lattice radio tower beside a small lit shed, wire antennas strung from the tower, frost on the grass, a clear starry sky.

### Weekend 01 · The Bay Hotel · `bay-hotel`
A two-storey brick small-town hotel on a snowy main street at night during a winter carnival, strings of coloured lights, a snowmobile parked outside, an ice sculpture, a lit bar window.

---

When you have a few, push them to `images/headers/` or send them to Claude. Each page will show the photo if there is one and fall back to the drawing if not.


---

# Exhibit photos (optional)

None of these prompts give anything away: they describe places, not what happened there. Each one notes which envelope it appears in, so nothing shows up before its round.

These sit inside an exhibit, above its caption. They're for atmosphere only: the caption always carries anything a clue needs, so a case works the same without them. Use the same shared style, but they can be daytime and don't need the dark left side. Aim for about 1200 × 800.

Save as `images/cases/<slug>/<name>.webp` (or .jpg), under about 150 KB.

### Lock Thirty-Two · `lock-thirty-two`
- `boathouse` (exhibit 1-08, Envelope 1) **REDO, replace the current file:** 1993 police photograph, colour print, overcast light after rain. Straight-on view from the river of an old single-slip cottage boathouse: a long, plain wooden shed built out over the water on heavy timber cribs, with tight weathered board walls, a sound cedar-shingle roof and an open front. Inside, dark river water fills the middle, and a narrow plank dock runs around the boat on three sides, joined to the walls. A small 1970s wooden runabout floats low in that water, bow toward the back wall, with ropes to cleats on the dock. The back wall is solid boards in deep shadow. Trees close behind on the bank.
  - Reject it if: the boat rests on a floor or deck, there is no water around the boat, or daylight shows through the walls.
- `dock` (exhibit 2-08, Envelope 2) **REDO, replace the current file:** 1993 colour snapshot from a cottage lawn, looking straight across a narrow, calm river about 60 metres wide. On the far bank stands an old wooden covered boat slip: a weathered shed roof and board walls over the water, with a short wooden dock running along its outside. A small plain aluminum boat with an outboard motor is tied to that dock. Pine trees behind, slight summer haze, a strip of grass in the foreground.
  - Reject it if: the camera is on the same shore as the boathouse, the water looks like a wide lake, or there is a sailboat.

### Seventy-Three · `seventy-three`
- `shack` (exhibit 1-04, Envelope 1): Inside a small farm radio shack at night, 1990s amateur radio transceivers on a desk, a paper log book open under a desk lamp, a map of the world on the wall, flash photo look. No readable text.


---

# Choosing which image to keep

When there are several takes, keep the one that passes the most of these, in this order:

1. **No readable text, logos or people.** Any lettering, even garbled, is a fail. So is a face or a figure.
2. **Right era.** Nothing newer than the case year: no modern cars, LED lights, satellite dishes, solar panels or phones.
3. **Matches the prompt.** The key things named in the prompt are there (for example the tower, the lock gates, the lit window).
4. **Header framing.** The subject is in the right third and lower half, and the left 45% is dark and plain enough for white title text. If it's mirrored, flip it rather than discard it.
5. **Phone crop.** Cropped to the right third at about 1:1, it still reads as the place.
6. **Mood.** Night or dusk, muted, film grain, quiet. Not glossy or dramatic.

Exhibit photos skip rule 4; for them, check that nothing in the picture could be mistaken for a clue (no visible numbers, clocks, names or documents).

Save the keeper as `.webp`, under about 200 KB for headers and 150 KB for exhibit photos.
