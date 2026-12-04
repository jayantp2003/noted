# Kaese — Image generation prompts for Gemini

Every prompt is named after the file it should be saved as, under `Kaese/assets/game/` (see `game/ASSET_GUIDE.md`). Drop the file in, refresh, and the game picks it up.

## 0. How to use this sheet

**Build each prompt as: `[STYLE BLOCK] + [SUBJECT]`.** Paste the style block for the asset type first, then the subject line. The style block keeps all ~150 images looking like one game.

**Look to match.** Your reference folder and the existing art are Edo-period woodblock prints (Hokusai's *Hyaku Monogatari*, Yoshitoshi's *New Forms of 36 Ghosts*, Sekien's *Gazu Hyakki Yagyō*). The game's existing portraits and `memory.jpg` are real prints, so generated art should look like it belongs next to them: flat colour, ink outlines, paper grain, Prussian-blue night skies. Avoid glossy, photoreal or anime rendering.

**Aspect ratios.** Gemini only offers fixed ratios.
- Backgrounds and event stills: **16:9**, then crop or resize to 1920×1080.
- Portraits: **9:16**, then crop to about 900×1400 (a 9:14 ratio, so trim a little off the sides).

**Transparency (portraits).** Gemini will not give you a real alpha channel. Every portrait prompt asks for a *flat solid #00FF00 background*. Remove it afterwards (remove.bg, Photoshop "Select subject", or `rembg`) and save as PNG or WebP. Keep the feet or waist on the bottom edge of the canvas, as the guide says.

**Consistency tips.**
1. Generate **Tsuyu first** (§3.1). Pick the best result and attach it as a *reference image* to every other portrait prompt that includes her, with the line "keep the same character design as the reference image".
2. Do the same per location: attach the day background when generating its night version.
3. If Gemini adds text or signatures to prints, re-run with the negative block. Never ask it to write Japanese text; add titles in the game's own fonts.
4. Render 3–4 candidates per prompt and keep the best. Portraits and backgrounds that are too detailed read badly under the text box, so prefer calm areas in the lower third.

---

## 1. Style blocks (paste at the start of every prompt)

**STYLE-BG** (backgrounds, 16:9)
> Edo-period ukiyo-e woodblock print landscape in the manner of Hokusai and Hiroshige, with a touch of Yoshitoshi's ghost prints. Flat areas of colour, bold black ink outlines, visible washi paper grain, slightly faded pigments, bokashi gradient in the sky. Limited palette of Prussian blue, indigo, ink black, aged cream and muted vermilion. Wide 16:9 composition. Leave the lower third visually quiet and low-detail so dialogue text can sit over it. No people in the foreground unless stated. No text, no signature, no seals, no border, no modern elements, no 3D render look.

**STYLE-PORTRAIT** (characters, 9:16)
> Full-length standing character in the style of an Edo-period ukiyo-e woodblock print (Yoshitoshi, Kuniyoshi): bold black ink outlines, flat colour, subtle paper texture, elegant stylised folds in the clothing. Figure centred, from head to feet or head to waist as stated, facing slightly toward the viewer. Plain flat solid #00FF00 green background only, no ground, no shadow, no props floating behind. No text, no signature, no frame. 9:16 vertical.

**STYLE-CG** (event stills, 16:9)
> Dramatic full-scene ukiyo-e woodblock print in the manner of Yoshitoshi's 'New Forms of Thirty-Six Ghosts' and Hokusai's 'Hyaku Monogatari'. Strong diagonal composition, bold ink outlines, flat colour, restrained palette with one accent colour (stated per image), visible washi texture. 16:9. Cinematic but still clearly a woodblock print. No text, no signature, no seals, no border.

**NEGATIVE** (append to anything that goes wrong)
> Avoid: photorealism, 3D render, anime or manga style, glossy shading, lens flare, text, lettering, kanji, watermark, signature, modern objects, gore, western fantasy styling.

---

## 2. Backgrounds — `bg/<name>`

Unless noted, start every prompt with **STYLE-BG**.

### 2.1 Core set (the 14 names the game already asks for)

| File          | Prompt                                                                                                                                                                                                                                                                                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `bg/title`    | A lone traveller in a wide straw hat and cloak, seen from behind, walking a mountain road at dusk toward a pale torii gate. Seven paper lanterns hang along the road, only one lit. A huge, faint, long-haired woman's face is hidden in the clouds above, drawn in the same ink as the sky. Deep indigo sky, thin crescent moon. Large empty area in the centre for the game title. |
| `bg/hub`      | Interior of a small inn room at night, in 1634. Tatami, a low writing desk with an open journal and brush, sliding shoji screens glowing amber from a lantern outside. Seven candle stands on a shelf along the wall, in shadow. Warm light against deep blue shadow, a single rolled futon in the corner. Quiet, safe, a little lonely.                                             |
| `bg/road`     | An empty Edo-period highway at dusk, a packed-earth road between cedar trees and rice fields, a wooden milestone, distant mountains in layered blue bokashi. A thin mist at ground level and one crow on a signpost. Sun almost gone, sky fading from orange to indigo.                                                                                                              |
| `bg/himeji`   | Interior of Himeji Castle, a long polished wooden corridor with sliding fusuma screens painted with faded cranes, a steep wooden stair, narrow barred windows letting in cold blue light. Armour racks along one wall. The corridor seems too long and slightly too empty.                                                                                                           |
| `bg/well`     | A square stone well in a castle courtyard at night, under an old pine and a pale moon. Mist rises from the dark mouth of the well, water reflects a smudge of white. Ten ceramic plates are stacked on the rim, nine whole, a gap where the tenth should be. Prussian blue night, black pine, white mist.                                                                            |
| `bg/inn`      | A remote mountain inn at dusk: a thatched two-storey building on a steep slope, paper lanterns glowing, rice-straw rope at the eaves, a storehouse (kura) behind with a heavy door. Cedar forest and cold mist behind. The warm windows should look inviting in a way that feels slightly wrong.                                                                                     |
| `bg/edo`      | The inside of a samurai's modest house in Yotsuya, Edo. A long hall with tatami and a hanging paper lantern, a family shrine shelf, a rain-streaked veranda showing a narrow canal outside. Damp stains on the plaster, a single paper charm on a pillar. Cold grey-blue light.                                                                                                      |
| `bg/nagasaki` | Nagasaki harbour at the Obon festival, 1630s. Hundreds of floating paper lanterns on dark water, wooden houses on the hillside, a Chinese-style junk and a Dutch ship at anchor. Warm orange glow against deep blue evening. Tombstones on a slope above the town. Mood of mourning and celebration at once.                                                                         |
| `bg/dewa`     | A snowbound village in the mountains of Dewa, thatched farmhouses with heavy snow on the roofs, smoke rising, a frozen stream, a track leading up to a pass shrouded in cloud. Pale blue-white palette with a single warm window. Heavy sky, wind-blown snow in horizontal strokes.                                                                                                  |
| `bg/nasu`     | The Killing Stone at Nasu: a huge black volcanic rock bound with a thick straw rope (shimenawa) and paper streamers, sitting in a barren valley of yellow sulphur and steaming vents. Dead birds scattered on the ground. Sickly yellow-green haze, grey sky, black rock, white steam.                                                                                               |
| `bg/kyoto`    | Kifune Shrine in the mountains north of Kyoto at twilight, a long stone staircase flanked by red lanterns climbing between enormous cedars, mossy roots, a small torii at the top. Cold blue shadows, red lantern glow, a river valley below.                                                                                                                                        |
| `bg/night`    | A generic dark interior of a rural Edo-period room at night, tatami, a single paper lamp on the floor casting a small orange pool, everything else blue-black. A shoji screen on one side shows the faint outline of a tree.                                                                                                                                                         |
| `bg/osorezan` | Mount Osore's Lake Usori at night: pale white sulphur beach, green-grey water, small wooden windmills (kazaguruma) and stone cairns in rows, yellow volcanic vents steaming, jagged mountains behind. The Sanzu River bridge visible at the far left. Ash falling, a pale moon. Cold, empty, otherworldly.                                                                           |
| `bg/memory`   | The Kagami clan compound on the night of the massacre, seen from the garden. A great wooden house with every shoji lit blood-red from within, a lantern-lit mirror hall, silhouettes cut into the screens, cedar grove behind. Black sky, blood-red windows, white gravel. Use a sickly, slightly distorted perspective as if remembered, not seen.                                  |

### 2.2 Scene-specific overrides — `bg/<script>__<scene>`

The game currently reuses the generic `night` background for most night scenes, so every dark scene looks identical. These overrides fix that. **An override lasts for the whole scene.** Only use one where the scene stays in one place. Skip `himeji__day2`, `edo__sites`, `nagasaki__dawn` and any scene that jumps between locations.

**Himeji**

| File | Prompt |
|---|---|
| `bg/himeji__start` | Himeji Castle seen from the road below, white keep rising over cherry trees, a gate and a stone ramp, a washerwoman's line of laundry in the foreground. Overcast morning. |
| `bg/himeji__brief` | The steward's small private room: closed shoji, a cold charcoal brazier, an ink stone and a ledger, a single hanging scroll of a crane. Dim and airless. |
| `bg/himeji__day1` | The castle grounds by day: the temple graveyard with tiny moss-covered gravestones, the servants' quarter with laundry on poles, a plate storeroom door ajar in the background. Flat grey light. |

**The Inn**

| File | Prompt |
|---|---|
| `bg/inn__start` | The inn's entrance hall: the whole family kneeling in a row on the wooden floor with their foreheads on the boards, a lamp between them, shadows stretching toward the viewer. A heavy beam above. |
| `bg/inn__evening` | The inn's dining room at supper: a long low table set with steaming rice, miso soup and pickles, the family seated and smiling but with no bowls in front of them. Shoji behind, one lamp, dark corners. |
| `bg/inn__dawn` | The inn's storehouse (kura) interior at first light: wooden shelves, rice sacks, a monk's satchel on a shelf, long scratches clawed into the *inside* of the heavy door. Cold pale light through a high slit window. |
| `bg/inn__hold` | The inn's courtyard before sunrise, mist, salt scattered on the ground in a line, five dark futon-shaped shapes on the veranda, the sky just starting to grey. Tense and silent. |

**Edo**

| File | Prompt |
|---|---|
| `bg/edo__start` | The gate and front garden of Tamiya Iemon's house in Yotsuya at dusk, a wooden gatehouse, a stone lantern, a crooked pine, damp paving. A figure's silhouette in an upstairs window. |
| `bg/edo__bride` | A bedroom with a veiled bride seated before a mirror stand, a lacquered cosmetics box open beside her, a pale hand covering half her face. Dim lamplight. |
| `bg/edo__street` | A rainy Yotsuya street at evening: wooden shopfronts, paper umbrellas, the apothecary's hanging sign, a narrow canal with a small comb lying in the water. |
| `bg/edo__night` | The long hall of the Tamiya house at night, one tall hanging lantern whose paper has begun to swell and sag into a distorted face-like shape. Cold blue shadows, a lone cushion on the tatami. |
| `bg/edo__hall` | A grand audience hall in a daimyo's residence, a raised dais with a screen painted with pines, rows of lit stone and paper lanterns, formal kneeling retainers as silhouettes. |
| `bg/edo__judgement` | The same audience hall, lanterns beginning to gutter out one by one, long shadows on the screen behind the dais. |

**Nagasaki**

| File | Prompt |
|---|---|
| `bg/nagasaki__start` | A narrow Nagasaki street of tiled-roof houses, Obon lanterns hanging between eaves, the harbour and a Dutch ship at the end of the lane. Dusk, warm lanterns. |
| `bg/nagasaki__night1` | A scholar-interpreter's house at night: a small room with a futon, a desk of Dutch books, paper talismans pasted on every wall and window, a lantern outside the shoji throwing a peony-shaped glow. Hint of a figure outside. |
| `bg/nagasaki__night2` | The same house's veranda and doorstep, a single peony-patterned paper lantern left on the stone step, geta prints on wet stone, harbour lights beyond. |
| `bg/nagasaki__cooper` | A cooper's workshop at night: barrel staves, hoops, a half-built tub, a hidden niche with a tiny wooden cross behind a barrel, a single candle. Secretive and tense. |
| `bg/nagasaki__judgement` | A harbour jetty at night, a small fishing boat tied up, lanterns floating on the black water, distant hill with temple lights. |

**Dewa**

| File | Prompt |
|---|---|
| `bg/dewa__pass` | A mountain pass in a raging blizzard at night, horizontal white snow, black pine trunks, a faint pale shape in the snow-cloud above the path. Almost monochrome. |
| `bg/dewa__house` | The inside of a woodcutter's farmhouse: a sunken hearth (irori) with a dying fire, two small children sleeping on bare tatami with no quilts, frost patterns on the shoji. |
| `bg/dewa__village` | The same village by day: houses with strangers' things visible (a pilgrim's bell, a Kyoto silk sash hung to dry), a locked storehouse, a temple register on a lectern. Pale light. |
| `bg/dewa__seance` | A small shrine room with an old blind priestess seated at a low altar, white strips of paper (shide) hanging, seven bowls of salt, a ring of faint figures made of snow standing in the dark. |
| `bg/dewa__headman` | The headman's large farmhouse hall, shelves of travellers' goods behind a half-open door, a fire, hard faces in the dark. |
| `bg/dewa__assembly` | A village meeting in a big barn, rows of villagers and a pair of samurai inspectors on a raised platform, lamplight, snow banked outside the open door. |

**Nasu**

| File | Prompt |
|---|---|
| `bg/nasu__start` | The approach to the Killing Stone: a path across yellow sulphur flats, dead birds and tufts of withered grass, steam venting, a young monk's silhouette at the stone with a hammer. |
| `bg/nasu__mori` | A hollow in the sulphur fields where dead sparrows lie in a ring, pale yellow ground, thin steam. |
| `bg/nasu__vigil` | A monk's rough hut at night, a small altar, a fire, a rope-and-ofuda pattern on the wall, a pale court lady's silhouette on the shoji. |
| `bg/nasu__audience` | The Killing Stone at night, the straw rope glowing faintly gold, the face of a beautiful court lady half-formed in the rock's cracks, nine pale fox-tails of mist curling out. |
| `bg/nasu__wager` | A sugoroku board on a flat rock before the stone, white and black counters, two dice, a silk sleeve reaching in from the dark. |
| `bg/nasu__hammer` | The Killing Stone with a hairline crack of light across its face, steam pouring out, a monk's hammer raised in silhouette against a purple-black sky. |

**Kyoto**

| File               | Prompt                                                                                                                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `bg/kyoto__start`  | A cloth merchant's shop in Kyoto, bolts of dyed silk stacked to the ceiling, a family kneeling around a black funeral screen. Sombre.                                                      |
| `bg/kyoto__mori`   | A Kyoto street of merchants' warehouses, a narrow pawnshop sign, a puddle in a stone path.                                                                                                 |
| `bg/kyoto__day`    | A back tenement alley in Kyoto, laundry, a cramped room with a thin woman at a window, her shadow lagging a little behind her.                                                             |
| `bg/kyoto__night5` | The sacred cedar grove at Kifune at night, a ring of enormous trunks, three small candles flickering at the base of one tree, straw dolls and nails glinting in the bark. Black and amber. |
| `bg/kyoto__night6` | The same cedar grove, deeper in, thinner light, scores of nail-pocked trunks, a barely visible white figure on a path of roots.                                                            |
| `bg/kyoto__night7` | The same grove with the full moon directly above the central cedar, a white shape with an iron crown of three candles at its base, a hundred straw dolls hanging like fruit.               |
| `bg/kyoto__osen`   | O-Sen's tenement room by lamp: a bare room with a kettle and a straw doll on a shelf, a hammer on a mat, a mirror turned to the wall.                                                      |
| `bg/kyoto__expose` | A guild hall in Kyoto: a long room of merchants in formal dress, a ledger open on a lacquer table, a magistrate's screen behind.                                                           |
|                    |                                                                                                                                                                                            |

**Hub and finale**

| File                 | Prompt                                                                                                                                                                                                                                                                                        |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bg/hub__tell`       | Same room as `bg/hub`, in close-up on the writing desk: the open journal with an ink-wet page, one candle freshly lit in front of it, steam from a tea bowl.                                                                                                                                  |
| `bg/road__meet1`     | Empty road at dusk with a single red-and-white umbrella in the distance, a mist rolling along the ground. (Use for all four Kuchisake-onna meetings, or give each a darker, later hour: `road__meet2` dusk deepening, `road__meet3` near dark, `road__meet4` night road on Osorezan's slope.) |
| `bg/finale__start`   | The Osorezan road at night leading up to the lake, wind-blown ash, stone Jizō statues with red bibs along the path, stacked pebbles, a pale sky.                                                                                                                                              |
| `bg/finale__rite`    | The shore of Lake Usori: seven candles burning in a ring on the white sulphur sand, a seven-stage altar, a faint ring of stones, mist and a distant lake.                                                                                                                                     |
| `bg/finale__resolve` | The same shore at the edge of dawn, a thin line of light on the water, the seven candles burnt almost to nothing.                                                                                                                                                                             |

---

## 3. Portraits — `portraits/<name>`

Use **STYLE-PORTRAIT**. Specify "head to feet" or "head to waist" as noted. Already present: `mariya`, `o-sen`, `oiwa`, `okiku`, `the-eldest-head`, `the-woman`, `yuki-onna`. Missing ones are listed below.

### 3.1 Tsuyu and her variants (generate these first)

| File | Prompt |
|---|---|
| `tsuyu` | A young woman in her late teens, a travelling exorcist (onmyōji-style) in 1634, long black hair tied back with a plain cord, plain indigo travelling kimono under a white-and-grey short haori, a woven straw hat tied at her back, ofuda charms tucked in her sash, a string of prayer beads in one hand, a small bronze hand-mirror hanging from her belt. Calm, observant, tired eyes. Head to feet. |
| `tsuyu__mid` | Same character, hair slightly loose at the temples, sleeves a little frayed, shadows under her eyes, expression harder. |
| `tsuyu__high` | Same character, hair mostly loose and wild over one shoulder, face paler, a faint scar-like pale line near her mouth, charms fraying, eyes hard and a little too still. |
| `tsuyu__deep` | Same character, hair fully loose and half-covering her face, skin ghost-pale, dark rings under her eyes, an unnatural calm smile, shadow behind her slightly too long. |

Scarred variants (optional; the game doesn't read them yet but they fit the Kuchisake-onna scars): `tsuyu__scar1` thin pale cut at the corner of one lip; `tsuyu__scar2` both corners; `tsuyu__scar3` worse. Same pose and clothes.

### 3.2 Recurring

| File | Prompt |
|---|---|
| `mori-kansai` | A thin man in his forties, a scholar-physician or chronicler, round-shouldered, wearing a rumpled grey-brown robe and a stained scholar's cap, carrying a heavy stack of bound books and a brush case, spectacles perched on his nose, sceptical half-smile, ink on his fingers. Head to feet. |
| `mori-kansai__dewa` | Same man in a thick quilted winter coat, a straw rain-cape and snow-crusted boots, the stack of books wrapped in oilcloth. |
| `the-itako` | An old blind itako (Osorezan spirit medium), white robe, black overcoat, a long string of large prayer beads, white eyes, a small bell and a tiny wooden staff, kneeling or standing with head tilted as if listening. Head to feet. |

### 3.3 Himeji

| File | Prompt |
|---|---|
| `aoyama-tetsuzan` | A stern castle steward in his fifties, formal dark kamishimo, shaved temples and a small topknot, a closed fan in hand, a face composed to hide fear. Head to feet. |
| `shume` | A young samurai of about twenty-two, the steward's son, in a slightly crumpled formal robe, thin and nervous, fingers tightly interlaced, eyes downcast, nine small white plates stacked in the crook of his arm. Head to feet. |
| `o-kane` | A middle-aged laundress, sleeves tied back with a cord, red hands, grey-streaked hair in a bun, a basket of washing on one hip, wary and sad. Head to feet. |

### 3.4 Mountain Inn

| File | Prompt |
|---|---|
| `gohei` | A smiling innkeeper in his fifties, plain brown kimono with a folded apron, bald crown, hands clasped in apology, a smile slightly too wide and fixed, a very thin red line around his neck. Head to feet. |
| `the-wife` | A soft-faced middle-aged woman in a plain kimono kneeling, hands in lap, a tearful smile, a thin red line at her throat, her hair carefully combed. Head to waist. |
| `the-son` | A tall young man in work clothes, bowing, face shadowed, hands tight, a thin red line around his neck, an unreadable look. Head to feet. |
| `grandmother` | A very old woman in a white robe, silver hair in a bun, gnarled hands, a gentle toothless smile, eyes glassy and unblinking. Head to waist. |
| `tama` | A fourteen-year-old pilgrim girl in a white pilgrim's tunic and straw sandals, a small bundle on her back, a bell on a staff, big wary eyes, a half-smile. Head to feet. |

### 3.5 Edo

| File | Prompt |
|---|---|
| `iemon` | A handsome, cold masterless samurai in his thirties, two swords at his belt, black kimono, a slightly sneering mouth, a charming but empty smile. Head to feet. |
| `o-ume` | A veiled young bride in a white wedding kimono with a white hood, one hand covering half her face, sleeve trembling, the visible side of her face drooping slightly. Head to feet. |
| `o-maki` | A middle-aged maid in a plain dark kimono, hands twisting a hand-towel, anxious, eyes darting to the side. Head to waist. |
| `apothecary` | An elderly herbalist in a green-brown robe, glasses on a cord, a tray of drawers and small scales, a nervous smile and ink-stained fingers. Head to feet. |
| `priest` | A calm Shinto priest at an Inari shrine in white and pale-blue robes, tall black eboshi hat, a gohei wand, an expression of tired kindness. Head to feet. |

### 3.6 Nagasaki

| File | Prompt |
|---|---|
| `shinzo` | A thin young interpreter in a Dutch-influenced short coat over a kimono, a cough into a bloodstained sleeve, a feverish smile. Head to feet. |
| `shinzo-s-mother` | An elderly mother in a plain grey kimono with a head-cloth, clutching a fistful of paper talismans, face worn with worry. Head to waist. |
| `joao` | A burly middle-aged cooper in work clothes with a leather apron, big hands, a thick short beard, a hidden small cross at his throat, cautious eyes. Head to feet. |
| `magistrate` | A Nagasaki official in formal samurai dress, stiff and watchful, a folded fan, a cold bureaucratic expression. Head to feet. |

### 3.7 Dewa

| File | Prompt |
|---|---|
| `tobei` | A bulky village headman in his sixties in a heavy quilted coat, small greedy eyes, a forced smile, hands in his sleeves. Head to feet. |
| `minokichi` | A young woodcutter with an axe over his shoulder, straw snow-boots, a honest wind-burnt face, a cautious smile. Head to feet. |
| `o-yuki` | A quiet beautiful woman in a plain white kimono with long black hair, unusually pale, hands folded, no breath mist in the cold air. Head to waist. |
| `sayo` | A tiny blind old itako in a white robe, hunched, white eyes, a bell and a staff, wizened and amused. Head to feet. |
| `child` | A small child of about six in a thin white kimono and straw sandals, barefoot in the snow, calm and curious, no coat. Head to feet. |

### 3.8 Nasu

| File | Prompt |
|---|---|
| `gensho` | A young earnest monk in plain black robes, a mallet in one hand and a rosary in the other, exhausted eyes, yellow sulphur dust on his hem. Head to feet. |
| `tamamo` | An impossibly beautiful court lady in a layered twelve-layer junihitoe robe in autumn colours, long black hair to the ground, a sleeve covering the lower half of her face, nine faint fox-tails of smoke behind her, eyes narrow and amused. Head to feet. |

### 3.9 Kyoto

| File | Prompt |
|---|---|
| `omiya-jihei` | A prosperous middle-aged cloth merchant in fine dark silk, a smug well-fed face gone grey with fear, hands clutching a rosary. Head to feet. |
| `the-pawnbroker` | An old pawnbroker behind a low counter, thin spectacles, a ledger in front of him, narrow eyes. Head to waist. |
| `the-priest` | A Kifune shrine priest in white and pale-blue robes, tall eboshi, white hair, a calm but warning expression, a purifying wand. Head to feet. |

---

## 4. Event stills (CG) — `cg/<script>__<scene>`

Use **STYLE-CG**. Accent colour is given in brackets. Already present: `cg/memory.jpg` (shared fallback for all memory scenes).

### 4.1 Memory fragments — `cg/memory__<city>`

One per city. They show Tsuyu's recovered memory of the massacre night; the game shows them full-screen for fragment scenes. Muted black-and-red, slightly distorted perspective.

| File | Prompt |
|---|---|
| `cg/memory__himeji` | [accent: dark teal] A woman in a mirror hall holding a lamp, counting aloud, rows of bronze mirrors reflecting her face again and again, a shape running in the corridor behind. Nine mirrors lit, one empty hook. |
| `cg/memory__inn` | [accent: blood red] Heads with trailing hair and organs flying across a thatched roof under a huge moon, seen from inside through a gap in a screen. |
| `cg/memory__edo` | [accent: pale yellow] A ring of dead figures in white robes, their mouths forming a single syllable, standing around a kneeling girl in a lamp-lit room. |
| `cg/memory__nagasaki` | [accent: amber] A magistrate's desk with a huge ledger open, rows of tiny spirit-seals pressed into it, a mirror leaning on the desk showing a girl with no face. |
| `cg/memory__dewa` | [accent: ice blue] An old woodcutter on a ridge pointing toward a cedar grove where a faceless woman and a small running child are silhouetted against the moon. |
| `cg/memory__nasu` | [accent: sulphur yellow] A court lady in a twelve-layer robe whispering three claims into the ear of a girl, a shadowed mirror between them. |
| `cg/memory__kyoto` | [accent: iron grey and red] A girl's face inside an iron crown with three lit candles, seven nights marked on a post, a straw doll with seven nails. |

### 4.2 Verdict and failure stills

Each shows the outcome of the case. Pick these first if time is short: the four Okiku/Oiwa/Yuki-onna/Tamamo ones and the `finale__*` set.

**Himeji**

| File | Prompt |
|---|---|
| `cg/himeji__v_release_both` | [pale gold] Dawn over a castle well, two pale translucent figures, a woman and a baby, rising together into the first light while a lantern burns beside the well. |
| `cg/himeji__v_release_okiku` | [soft white] A lone ghost woman at a well dissolving into mist while, in the corner of the frame, a tiny second ghost cries by a gravestone. |
| `cg/himeji__v_seal` | [dark blue] A talisman-sealed stone slab over the mouth of the well, rope and paper, and long pale arms and fingers pressing against it from below. |
| `cg/himeji__v_destroy` | [fire orange] A white flame consuming a woman's silhouette beside the well, fading to ash, a priest turning away with his hand over his face. |
| `cg/himeji__failure` | [black and white] Pale hands dragging a young woman in a travelling hat over the lip of a well, hair spiralling in dark water. |

**The Inn**

| File | Prompt |
|---|---|
| `cg/inn__v_destroy` | [orange] Sunrise through a rice-paper door, five headless bodies in a row and five severed heads on the floor, white hair trailing, screaming as the sun touches them. No gore, only stylised ink shapes. |
| `cg/inn__v_purify` | [pale blue] A tearful family kneeling in a circle around a young girl pilgrim's empty sandals, one lantern, a thin red line in the air. |
| `cg/inn__v_seal` | [deep blue] A bronze mirror held up before a row of heads, each sucked into the glass in a spiral of hair. |
| `cg/inn__v_flee` | [warm dawn] Tsuyu and Tama running down the mountain road at first light, a lit inn behind them with five pale faces in the windows. |
| `cg/inn__failure` | [blood red] A woman asleep on tatami with a huge floating head hovering over her throat, a girl's sandals just visible outside the door. |

**Edo**

| File | Prompt |
|---|---|
| `cg/edo__v_enshrine` | [warm gold] A small Inari shrine covered in straw dolls and offerings, a woman in white robes bowing in gratitude at its steps, soft dawn light. |
| `cg/edo__v_blood` | [blood red] A woman's ghost with a swollen drooping face leaning over a samurai in a lantern-lit room, her long hair coiling around his throat, a bride's silhouette sleeping beside him. |
| `cg/edo__v_destroy` | [orange] A white exorcism fire licking a lantern shaped like a woman's face, Iemon laughing in the foreground counting coins. |
| `cg/edo__v_seal` | [dark teal] A lantern wrapped in paper charms and sealed with a rope, a swollen face shape visible inside pressing at the paper. |
| `cg/edo__v_seal_mirror` | [dark violet] A bronze mirror with a long-haired woman's shape pulled screaming into its surface, hair trailing out like smoke. |
| `cg/edo__failure` | [muted grey] A woman being flogged at a post in a courtyard, a crowd of onlookers, and in the crowd a white-robed figure with a swollen face staring at the girl's shadow. |

**Nagasaki**

| File | Prompt |
|---|---|
| `cg/nagasaki__v_shield` | [harbour gold] A fishing boat on dark water with a small cross-marked lantern, a woman's ghost rising in a white veil as hidden Christians kneel in prayer on deck and lanterns float around. |
| `cg/nagasaki__v_release` | [amber] A ghost girl departing into the lantern-filled sky while on the shore a young man whispers to a samurai. |
| `cg/nagasaki__v_peace` | [soft red] A sick young man asleep on a futon with a translucent girl's ghost seated beside him, a peony lantern between them, Obon lanterns outside. |
| `cg/nagasaki__v_destroy` | [fire orange] A peony lantern burning on a stone step, a girl's ghost screaming without sound as it burns, ash drifting to the harbour. |
| `cg/nagasaki__failure` | [grey] A bare floor with a wooden fumie plate, a foot pressing it, a hand with two missing fingers, an interrogator's silhouette. |

**Dewa**

| File | Prompt |
|---|---|
| `cg/dewa__v_keep` | [ice blue] A pale woman in white standing in falling snow in a doorway, children beside her, touching a young girl's eyelids, the village burning with lanterns behind them. |
| `cg/dewa__v_break` | [pale white] A snow woman looking at a girl with sad eyes and dissolving into drifting snow, a woodcutter holding two children in a doorway. |
| `cg/dewa__v_destroy` | [fire orange] A burning farmhouse and a white woman's silhouette in the flames, the woodcutter's body in the snow, two small figures out in the cold. |
| `cg/dewa__failure` | [black and white] A woman bending over a girl in the snow, breathing a white mist from her lips, the girl's mouth open soundlessly. |

**Nasu**

| File | Prompt |
|---|---|
| `cg/nasu__v_pact` | [gold and violet] A court lady with a half-lifted sleeve revealing a blank, smooth, faceless oval, a girl describing her features with a hand gesture, the black stone intact behind them. |
| `cg/nasu__v_seal` | [muted brown] A monk and a girl retying a thick straw rope around a black stone, paper strips fluttering, yellow vapour curling away. |
| `cg/nasu__v_release` | [sulphur yellow] The black stone splitting in two and a huge nine-tailed fox of white vapour pouring out as a monk lies on the ground. |
| `cg/nasu__failure` | [violet] A court lady wearing Tsuyu's face, smiling, walking away over the sulphur fields, while the real Tsuyu kneels behind, blank-faced. |

**Kyoto**

| File | Prompt |
|---|---|
| `cg/kyoto__v_turn` | [warm gold] Two women kneeling at the foot of a cedar tree pulling iron nails from its bark by lantern, straw dolls being burnt in a small fire, the sky greying toward dawn. |
| `cg/kyoto__v_destroy` | [blood red] A thin woman in white collapsing at the foot of a cedar, an oni mask splitting off her face, a girl standing over her with a charred hand and a hard face. |
| `cg/kyoto__v_join` | [black and red] A tall horned figure, once a woman, walking into the dark mountains, a girl behind her holding a hammer. |
| `cg/kyoto__failure` | [pale blue] A woman's body seen from above lying at the foot of a cedar, a white figure standing above her looking down at her own corpse. |

### 4.3 Finale endings

| File                        | Prompt                                                                                                                                                                     |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cg/finale__e_named`        | [warm gold] A stall at a market with a finished book on it, a scholar's brush beside it, a girl standing at the edge of a lake behind with a name written in the sky.      |
| `cg/finale__e_judged_years` | [grey] A young woman's hands, the same hands, with grey hair falling over them, at the foot of Mount Osore.                                                                |
| `cg/finale__e_judged_sight` | [pale white] A blind young woman in white being led by an old itako, her eyes covered with a white cloth, seven candles burning behind her.                                |
| `cg/finale__e_judged_voice` | [dark grey] A closed journal on a stone, a brush laid across it, an empty speech bubble drawn in ink (no text), quiet lake behind.                                         |
| `cg/finale__e_judged_name`  | [pale grey] A traveller at a crossroads whom no one can introduce, a blank name tag on her pack, a mountain behind her.                                                    |
| `cg/finale__e_onryo`        | [black and red] Tsuyu lying in the ruined Kagami compound, face to the wall, a hammer and an iron nail beside her hand, red moon above the burned roof.                    |
| `cg/finale__e_shattered`    | [deep blue] A bronze mirror exploding into splinters, hundreds of faint faces flying out, seven candles snuffed out all at once.                                           |
| `cg/finale__e_sealed`       | [dark violet] A small child's hand opening a huge ledger, a cracked bronze mirror on a shelf behind.                                                                       |
| `cg/finale__e_mercy`        | [warm gold] A mountain inn at night with a lit lantern in the doorway, an open door and a traveller on the road toward it, faint ghostly figures drifting away into stars. |

---

## 5. Extra images the game can use beyond the asset list

These aren't named in the current asset guide. I've listed the file name each would take, so you can wire them in with a small code change (the guide's naming rule already supports scene stills) or use them for the title screen, marketing, loading screens and the journal.

### 5.1 Story stills for key dramatic beats (use as `cg/<script>__<scene>`)

| File | Prompt |
|---|---|
| `cg/himeji__day1_graveyard` | [teal] A small mossy grave beside the castle temple, a tiny gravestone dated a week before the main grave, a single child's toy resting on it. |
| `cg/himeji__hour_of_ox` | [dark blue] Okiku's long-haired ghost half out of the well beneath the moon, one long white finger lifted in counting, nine plates glinting on the rim. |
| `cg/inn__roof` | [moonlight blue] Five heads trailing red threads, flying across a thatched roof under a huge moon, one head looking back toward the viewer. |
| `cg/inn__family_room` | [amber] A bedroom lit by a single lantern, five headless bodies lying in neat rows on futons, five empty pillows. |
| `cg/edo__lantern_face` | [yellow-white] A hanging paper lantern distorting into a swollen woman's face with one half-closed eye, a hand-written seal across the forehead. |
| `cg/edo__comb` | [pale yellow] A comb in a canal with long black hair twisted around its teeth, water rippling. |
| `cg/nagasaki__peony_lantern` | [orange] A peony-shaped paper lantern glowing on a wet stone step, a faint cross shadow in its paper. |
| `cg/nagasaki__mirror_bones` | [pale blue] A mirror held up showing a skeleton in a white veil resting a hand on a sleeping man's hair. |
| `cg/dewa__pass_blizzard` | [white] A pale woman bending over a girl lying in a blizzard, breath-mist as a spiral between them. |
| `cg/dewa__children_no_quilts` | [pale blue] Two small children sleeping on bare tatami without covers, frost on the walls, the mother kneeling beside them with a hand outstretched. |
| `cg/nasu__sugoroku` | [yellow-green] A sugoroku board, a sleeve lifted to show a counter moved with a finger, Tsuyu watching. |
| `cg/nasu__stone_woman` | [violet] A woman's beautiful face emerging from the cracks in the black stone, one eye open. |
| `cg/kyoto__nail_tree` | [red and black] A cedar trunk studded with nails, a hundred straw dolls hanging, a woman's silhouette with three candles on her crown striking a nail by moonlight. |
| `cg/kyoto__ikiryo` | [pale lilac] A sleeping woman and above her a translucent horned double rising from her body, trailing hair. |
| `cg/finale__itako` | [pale white] An old blind itako speaking in a trance on the sulphur shore, a dead mother's face faintly drawn in the steam. |
| `cg/finale__akane_crossing` | [pale blue] A faceless woman in white walking across the black lake toward a small figure with a candle, ripples, the faintest ghost of a face. |
| `cg/finale__rite_seven_candles` | [warm gold] Seven candles in a ring on white sand, a girl at the centre with a bronze mirror in her hands. |
| `cg/finale__breaking` | [dark red] A mirror cracked down the middle, voices rendered as faint mouths floating out of the crack, a girl holding it. |

### 5.2 Kuchisake-onna road encounters (use as `cg/road__meet1` … `cg/road__meet4`)

Palette: red umbrella, white mask, dusk-grey road.

| File | Prompt |
|---|---|
| `cg/road__meet1` | [red] A tall woman in a red-and-white kimono carrying a red paper umbrella, a surgical-white mask over the lower half of her face, standing in the middle of an empty dusk road facing the viewer. |
| `cg/road__meet2` | [red] The same woman, the mask lowered to reveal a thin slit of a smile that stretches almost to her ears, a pair of long scissors held at her side. |
| `cg/road__meet3` | [red] The same woman, now stooping toward a little offering of sweets on the road, scissors lowered, her face still half-hidden. |
| `cg/road__meet4` | [red and black] The same woman following Tsuyu at a distance of twenty paces on a night road below Osorezan, her shadow longer than her body. |

### 5.3 Title, menu and journal art

| File | Prompt |
|---|---|
| `bg/slots` | A wooden writing desk with seven empty candle stands and an open blank journal, a brush resting across it, dim lamp. |
| `bg/journal` | A page of washi paper with a faint stain of ink, a pressed maple leaf, a brush stroke at the margin; use as a journal backdrop. |
| `bg/map` | A hand-drawn Edo-period map of Japan with seven small red-ringed city markers (Himeji, a mountain inn, Edo, Nagasaki, Dewa, Nasu, Kyoto) and Mount Osore at the far north. Faded ink on aged paper, rivers in blue, no readable text (leave the places as marks). |
| `cg/candle_unlit` | One unlit candle on a small stand, a thread of smoke curling up, in a dark room. |
| `cg/candle_lit` | The same candle lit, warm flame, a pale hand-shaped shadow behind it. |
| `cg/title_logo_bg` | An ornate hanging wooden sign board hung from a tree branch on a mountain road, blank (no text), a long-haired woman's face faintly visible in the wood grain. |

### 5.4 Extra supporting characters and monsters

Use **STYLE-PORTRAIT**.

| File                         | Prompt                                                                                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `portraits/kuchisake-onna`   | A tall woman in a red kimono with a white surgical mask and long straight black hair, holding long scissors and a red umbrella, face composed. Head to feet.       |
| `portraits/akane`            | A faceless woman in a tattered white burial kimono, long hair to the ground, a smooth blank oval where her face should be, hands folded. Head to feet.             |
| `portraits/akane__childhood` | A thirteen-year-old girl in a plain clan kimono with a bronze mirror held in both hands, looking down, frightened and defiant. Head to feet.                       |
| `portraits/tsuyu__childhood` | Same girl as above but with tied-back hair and a small black stripe on her sleeve, a candle in her hand, frowning. Head to feet.                                   |
| `portraits/shikigami`        | A small paper-doll spirit shaped like a bird, folded white paper with a single ink eye, wings spread, a streamer trailing from its tail. Head to feet (full body). |
| `portraits/omiya-family`     | A group of four frightened merchants in dark silk (father, mother, son, daughter) huddled together, faces grey. Full length.                                       |
| `portraits/congregation`     | Three hidden Christians in plain peasant clothes with small crosses hidden inside their sleeves, kneeling in prayer, eyes closed. Full length.                     |
| `portraits/villagers_dewa`   | A trio of hard-faced villagers in heavy winter coats, one holding a purse, one a pilgrim's bell, one a knife. Full length.                                         |

### 5.5 UI and atmosphere overlays (transparent PNG, make with a #00FF00 background and remove)

| File | Prompt |
|---|---|
| `fx/ink_vignette` | A soft black ink wash vignette frame for the screen edges, irregular, with darker clouds at the corners, centre fully empty. |
| `fx/paper_grain` | A seamless washi paper texture with faint fibres, cream, low contrast. |
| `fx/blood_ink_splash` | Three stylised ink splashes in deep red, woodblock-print look, for peril and failure screens. |
| `fx/talisman_border` | A decorative border made of repeating Buddhist paper talismans in vermilion on cream, no readable text, symmetrical. |
| `fx/hair_strands` | Long black hair strands drifting across the frame, as a transparent overlay for ghost scenes. |
| `fx/frost_edge` | Frost crystals along the edges of the frame, pale blue, for Dewa. |

---

## 6. Priorities if you can't generate everything

1. **Core backgrounds** (§2.1): 14 images. This alone removes every flat-colour fallback.
2. **Scene overrides for the `night` scenes** (§2.2): the `night` background is reused by ~35 scenes, so these give the biggest "each scene looks different" gain. Do the cedar grove (`kyoto__night5/6/7`), `dewa__pass`, `edo__night`, `inn__evening` and `nagasaki__night1/2` first.
3. **Tsuyu + Mori** (§3.1, §3.2): she's on screen constantly.
4. **The ten spirit portraits and the clients** (§3.3–3.9).
5. **Finale stills** (§4.3) and **verdict stills** (§4.2).
6. Everything in §5.
