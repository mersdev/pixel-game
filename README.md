# Melaka Story: The Missing Page

An original 16-bit-style top-down educational adventure inspired by the exploration feel of the Game Boy Advance era. Explore eight interconnected historical and interior maps, meet people and recover four fragments of a fictional grandmother's missing journal.

## Play
- Desktop: Arrow keys or WASD to walk; face a person, item or doorway and press Enter or E. Enter also starts/continues the story and confirms dialogue choices; use arrows to select a choice. Holding Enter cannot advance multiple lines.
- Touch: Hold a D-pad arrow to walk and tap A to interact. The startup tutorial disappears after movement.
- Visit houses by entering their doorways; terrain, water and furniture have collision. Follow the quest arrow/marker to the next goal.
- Voice automatically plays after the first interaction. Mute from the header. Conversations appear inside the 240×160 GBA-ratio game viewport in a retro green-framed, two-line pixel-font dialogue box. Enter completes the current typewriter page, advances the next page/line, or confirms a highlighted choice. Tap the dialogue panel on touch devices. The single Luna voice cue continues across pages.
- Progress autosaves locally. Continue from the title or use the restart control to begin again.

Four story chapters cover the traditional Parameswara/kancil legend, the growing riverside settlement, Sultanate trade, and 1511. Optional discoveries reward exploration. Wrong choices explain the reason and allow a retry. The adventure returns to grandmother's house for its resolution.

## Repository files
- index.html — bundled playable webpage using the actual Pixelcore engine
- audio/ — 12 local MP3 packs, 89 timed narration/dialogue cues recorded with en-SG-LunaNeural
- game-source.zip — complete editable source, original procedural maps and characters, all audio, build tool and engine
- DECISIONS.md — design and technical notes
- LICENSE-pixelcore — upstream MIT license
- LICENSE-font.txt — SIL Open Font License for the embedded Pixelify Sans font (Google Fonts)

The [Pixelcore](https://github.com/xikhar/pixelcore) engine is upstream commit 8c77ab403d5a7bcc9e23e34b65d0e24f82d043ac. Build the editable source with `node build/build-single.mjs index.html --out dist/index.html`, then copy the audio directory alongside it. No external service is needed at playback.

The fictional journey and stylized artwork do not claim to reproduce historical people or buildings exactly. The founding tale is identified as legend rather than established eyewitness fact. The art is original, inspired by the readability and perspective of early 16-bit RPGs; no Pokémon game assets are used.

## Sources in the journal
- [PERZIM Melaka Museum — Establishment of Melaka](https://icaption.perzim.gov.my/gm-pembukaan-melaka/)
- [Forest Research Institute Malaysia — Legendary Melaka tree](https://www.frim.gov.my/quicklinks/the-legendary-melaka-tree/)
- [University of Malaya Museum — Port and Pottery](https://museum.um.edu.my/port-and-pottery-rediscovering-ancient-and-contemporary-ceramics-of-malacca)
- [UNESCO — Historic Cities of the Straits of Malacca](https://whc.unesco.org/en/list/1223/)
- [Nintendo — Pokémon Ruby](https://www.nintendo.com/en-gb/Games/Game-Boy-Advance/Pokemon-Ruby-267167.html) — visual genre reference, not a source of art.
