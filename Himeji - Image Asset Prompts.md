# Kaese — Himeji: image prompts for the missing assets

These are the 14 images the long-form Himeji script asks for that are not yet in `Kaese/assets/game/`. Each prompt is named after the file to save. Drop the file into the folder shown, refresh the game, and it is used; no code change is needed.

Build each prompt as **style block + subject**. The style blocks (STYLE-BG, STYLE-PORTRAIT, STYLE-CG, NEGATIVE) are in section 1 of [Image Generation Prompts (Gemini)](Image%20Generation%20Prompts%20(Gemini).md). Formats accepted: webp, png, jpg.

**Keeping the castle consistent.** Attach the existing `bg/himeji.jpg` and `bg/well.jpg` as reference images to every background below, with the line "same castle, same palette and print style as the reference images". For the two night rooms, also attach the finished day version of the same place.

## Checklist

| # | File | Folder | Priority |
|---|---|---|---|
| 1 | `himeji_town` | `bg/` | High (opening and every "weeks later" scene) |
| 2 | `himeji_gate` | `bg/` | High |
| 3 | `himeji_office` | `bg/` | High |
| 4 | `himeji_graveyard` | `bg/` | High |
| 5 | `himeji_physician` | `bg/` | Medium |
| 6 | `himeji_store` | `bg/` | Medium |
| 7 | `himeji_laundry` | `bg/` | High |
| 8 | `himeji_plates` | `bg/` | High |
| 9 | `night_himeji_plates` | `bg/` | High |
| 10 | `night_himeji_room` | `bg/` | High |
| 11 | `himeji_wellcourt` | `bg/` | Medium |
| 12 | `himeji__well_face` | `cg/` | High |
| 13 | `doan` | `portraits/` | Medium |
| 14 | `stall-keeper` | `portraits/` | Low (optional; she speaks without a portrait today) |

Already present and used by the script: `bg/himeji`, `bg/himeji__start`, `bg/well`, `cg/himeji__day1_graveyard`, `cg/himeji__hour_of_ox`, the four verdict stills, the failure still, `fx/hair_strands`, and portraits for Aoyama, Mori, the priest, O-Kane, Shume and Okiku.

---

## Backgrounds — `bg/` (16:9, start each with STYLE-BG)

### 1. `bg/himeji_town`
> The castle town of Himeji in 1634 on an ordinary autumn afternoon. A packed-earth street of low wooden shopfronts with indigo shop curtains, a small arched timber bridge over a canal at the left, and beside the bridge an open tea stall with a bench, a kettle on a clay stove and a reed awning. A salt cart with straw sacks stands in the street; a child's wooden hoop lies against a wall. Far behind the roofs, the white tiered castle keep rises over the town. Mild grey-gold light, calm and busy, nothing sinister. People only as small distant figures.

### 2. `bg/himeji_gate`
> The rear service gate of Himeji Castle seen from just outside: a plain heavy gate of dark timber bound with iron straps, set in a white plastered wall on a stone base, one leaf standing open. Through the opening, a neglected garden path leads to a small roofed well-house in the distance, its frame of old silver-grey cedar with a bright new rope. A guard's bench and spear rack beside the gate, empty. Overcast afternoon, cool flat light; the well-house is small but the eye is drawn to it.

### 3. `bg/himeji_office`
> A castle steward's small private office in the afternoon, shoji screens closed so the light is dim and even. A low writing desk with brush, ink stone and ledgers laid out exactly square to the desk's edge, a cold charcoal brazier, shelves of bound account books tied with cord, a single hanging scroll of a crane. No cushion set out for a guest. Tidy, airless, severe. Muted cream, grey and ink black with one small touch of vermilion on a seal box.

### 4. `bg/himeji_graveyard`
> A small household temple graveyard inside the outer wall of a castle. A row of plain low gravestones along a white plastered back wall, moss on their shaded sides, three of them with fresh offerings: a bowl of rice and a child's folded paper toy. In the right background, a bare maple tree over a separate family plot, its red leaves fallen on the ground. A wooden bell frame at the left with a crow perched on it. Grey still daylight, green moss, one accent of red leaves.

### 5. `bg/himeji_physician`
> The household physician's room off a castle kitchen court, 1634. Bundles of roots and herbs hang drying from the rafters, a wall of small labelled medicine drawers, a stone mortar and a brass scale on a low table, a shelf of bound record books, a sliding door half open to a bright courtyard. Clean, bitter, orderly. Warm brown wood and dried-herb greens against cream paper walls.

### 6. `bg/himeji_store`
> A dim loft above a stable where the belongings of dead servants are kept. Rough plank floor, low sloping roof beams, a row of small cloth-wrapped bundles on a shelf, each tied with cord and hung with a blank wooden tag. One bundle in faded indigo cloth sits a little apart from the others in a shaft of dusty light from a slatted window. Straw on the floor, a ladder top at the edge of frame. Quiet and sad rather than frightening.

### 7. `bg/himeji_laundry`
> A castle laundry yard behind the kitchens on a windless day. Long stone washing troughs, bamboo drying poles on forked posts, and a row of white sheets hanging perfectly still and straight. Wooden tubs and a wringing post, wet flagstones, the white castle wall behind and a corner of tiled roof. Pale overcast light. The stillness of the sheets should feel slightly wrong.

### 8. `bg/himeji_plates`
> Interior of a thick-walled fireproof storehouse for a castle's porcelain, lit by daylight from the single open door. Deep shelves of pale paulownia-wood boxes, every one tied with cord and tagged, stacked in exact order, straw packing on the floor. On the lowest shelf, one longer black lacquered box with a gold crest shape on its lid (no lettering). Cool, orderly, silent. Cream wood, white plaster, black lacquer.

### 9. `bg/night_himeji_plates`
> The same porcelain storehouse at dusk, lit only by a single oil lamp standing on the floor. The long black lacquered box lies open on the boards with ten padded hollows, and nine white plates with blue painted rims are laid out in a row on the floor beside it, leaving a gap where a tenth would go. Shelves of pale boxes recede into blue-black shadow. Small warm pool of lamplight, everything else deep indigo. No people.

### 10. `bg/night_himeji_room`
> A small guest room in a castle's servants' wing at night. Tatami floor, a rolled-out futon, a single paper lamp, and an untouched supper tray left by the sliding door. A wrapped round shape the size of a hand mirror rests against the wall beside a traveller's pack. A shoji screen at the back shows the faint shadow of a pine branch. Orange lamp glow in a blue-black room. Lonely, watchful.

### 11. `bg/himeji_wellcourt`
> The old castle garden with the well, in plain afternoon daylight. An overgrown garden: leggy camellias, grass coming through the gravel, a stone lantern fallen on its side. At the far end a roofed well-house with a frame of silver-grey cedar, a new rope, and a heavy iron-banded plank lid weighted with a large stone. An old pine above. Flat ordinary daylight; here the well is only a well. Same layout as the night reference image.

---

## Event still — `cg/` (16:9, start with STYLE-CG)

### 12. `cg/himeji__well_face`
> Looking straight down into a round stone well at night. Black, perfectly still water fills the frame, and just beneath the unbroken surface floats the pale face of a young woman of about twenty, eyes open and calm, the colour of moonlight. Her long black hair spreads around her in the water as if in a current. The stone rim of the well curves around the edges of the image, with the corner of a lamp's glow on one side. Sorrowful, not monstrous; no blood, no wounds. Accent colour: moon white against Prussian blue and black.

---

## Portraits — `portraits/` (9:16, start with STYLE-PORTRAIT; remove the green background afterwards)

### 13. `portraits/doan`
> Dōan, the household physician of a castle, a soft, tidy man in his late forties with a shaved head, mild round face and tired, anxious eyes. He wears a plain dark grey-brown physician's robe with a short black jacket over it, and holds a small bound record book against his chest with both hands. Neat, careful, a little stooped, a man who has been frightened for months and got used to it. Shown from head to knees.

### 14. `portraits/stall-keeper` (optional)
> A tea-stall keeper in a castle town, a brisk, weathered woman of about fifty with her sleeves tied back by a cord, an indigo apron over a patched brown kimono, hair wrapped in a cloth. She holds a small iron kettle and looks at the viewer with frank, gossiping curiosity. Shown from head to knees.

---

## After generating

1. Save with the exact file name above (any of webp, png, jpg).
2. Backgrounds and the still: 1920×1080. Portraits: about 900×1400 with a transparent background.
3. Run `node tools/assets.js check` in the `game` folder to confirm the names are picked up.
