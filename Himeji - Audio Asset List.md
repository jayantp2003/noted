# Kaese — Himeji: audio assets needed

The long-form Himeji script names 7 sound effects and 3 ambience beds, and Himeji has no music of its own. None of these files exist yet, so the game currently plays its built-in synthesised stand-ins. Drop a file with the name below into the folder shown under `Kaese/assets/game/` and it replaces the stand-in; no code change is needed.

**Formats:** ogg, mp3, m4a or wav (ogg or mp3 preferred). **Loudness:** keep effects and beds well under the music; normalise to about −16 LUFS for music and beds, and peak effects at about −3 dB. **Loops:** ambience and music loop, so trim them to a clean loop point with no fade at either end.

## Sound effects — `sfx/` (one-shots)

| File | Where it plays | What it should sound like | Length |
|---|---|---|---|
| `drip` | Back gate, when Tsuyu first sees the well-house | One drop of water falling a long way into a deep stone shaft, with a long cold echo. Nothing else. | 2–3 s |
| `porcelain` | Plate store, the broken plate's pieces laid on the floor | Five pieces of fine porcelain set down one by one on wooden boards; small, careful clicks, not a smash. | 3–4 s |
| `clappers` | Tsuyu's room, the night watchman passing | A night watchman's wooden clappers (hyōshigi): two sharp knocks, a pause, two more, heard from outside through a wall, receding. | 4–6 s |
| `okiku_counting` | The well, first night | A young woman's voice from under water and under planks, counting slowly from one to nine in Japanese ("ichi-mai, ni-mai …"), patient and careful, then silence where ten should be. Muffled, wet, close reverb of a stone shaft. No music. **The most important sound in the city.** | 20–30 s |
| `okiku_shriek` | The well, if Tsuyu offers a false tenth | A woman's shriek rising up a stone shaft, starting far below and arriving all at once, then cutting off into ringing silence. Frightening but brief. | 3–5 s |
| `well_water` | Hour of the Ox, and the failure scene | A large body of still water shifting and tilting in a stone shaft: a deep slow slosh and a run of drips, no splash. | 4–6 s |
| `infant_cry` | "Weeks later" after releasing only Okiku | A baby crying thinly and tiredly, far off through walls, with no room tone; it should sound as if it has been crying for a long time. | 6–8 s |

## Ambience — `ambience/` (loops)

| File | Where it plays | What it should sound like | Length |
|---|---|---|---|
| `himeji_road` | The opening on the San'yō road | Open country in autumn: light wind in grass and pines, distant crows, a cart somewhere far off. Daylight, wide, calm. | 60–90 s loop |
| `himeji_temple` | The household graveyard | A walled temple yard: near silence, one crow, a broom sweeping gravel now and then, a faint wind bell. | 60–90 s loop |
| `well_night` | Both nights at the well | Deep night in a walled garden: almost no insects, a slow irregular drip echoing in stone, very low wind, an occasional creak of rope and old timber. Should feel like listening. | 90–120 s loop |

Optional, and used automatically if present:

| File | Where it plays | What it should sound like |
|---|---|---|
| `himeji` | Every Himeji scene with no bed of its own (office, physician, store, laundry, plate store) | Inside a large quiet castle by day: distant footsteps on wood, a far door sliding, kitchen sounds a long way off, muffled wind. |

## Music — `music/` (loops)

Only `hub`, `kyoto` and `finale` exist today. The script calls for silence at dusk in the plate store and at the well, so these tracks cover the daytime investigation and the last night.

| File | Where it plays | What it should sound like | Length |
|---|---|---|---|
| `himeji` | All Himeji scenes except where the script silences it | Sparse and cold: solo koto or shamisen with long gaps, a low shakuhachi drone underneath, slow, in a minor mode. Orderly and restrained, like the household. No percussion. | 2–3 min loop |
| `himeji__key` (optional) | The Hour of the Ox scene when the hidden key is in play | The same theme reduced to one sustained shakuhachi line and a single struck bowl bell at long intervals; grief rather than horror. | 2–3 min loop |

## Sources

Free, licence-clear places to look: Freesound (filter to CC0), Pixabay sound effects, and the BBC Sound Effects archive (personal and non-commercial use only). Traditional instrument loops can also be generated with a music model; `okiku_counting` is best recorded by a voice actor or generated with a Japanese text-to-speech voice and then filtered (low-pass, short stone reverb). Record the source and licence of each file in `assets/game/CREDITS.csv`.
