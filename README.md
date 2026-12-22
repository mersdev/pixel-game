# Melaka: The River Remembers
A fullscreen, non-combat, educational pixel adventure from the traditional founding legend through the growth of the settlement, trade under the Melaka Sultanate, and the Portuguese capture of 1511.

## Play
Move with arrows or A/D, jump with Space, and press E to talk to NPCs or use objects. On touch screens, hold the directional controls and tap Interact. Press F or the fullscreen button to enter browser fullscreen where supported. The game already fits the entire viewport. Collect four journal records, review the historical sources, and replay.

## Chapters
1. Watch Parameswara's legendary encounter beneath the Melaka tree with the mouse-deer and hunting dog.
2. Help the fishermen and carpenter with material delivery in an early riverside settlement.
3. Meet the harbour master and merchants; gather trade stories and check evidence.
4. Preserve written accounts during the historical changes of 1511.

This is a fictional record-keeper's journey, with invented conversations and stylised architecture rather than a literal reconstruction. The founding story is explicitly identified as a traditional legend, not an independently established event. No combat is simulated.

## Files
- index.html — self-contained playable build, requiring no network assets
- game-source.zip — editable game, four chapter plans, Pixelcore engine and build helper
- DECISIONS.md — design notes
- LICENSE-pixelcore — upstream MIT license
- The bundled [Pixelcore](https://github.com/xikhar/pixelcore) engine uses upstream commit 8c77ab403d5a7bcc9e23e34b65d0e24f82d043ac.

## References
- [PERZIM Melaka Museum — The Establishment of Melaka](https://icaption.perzim.gov.my/gm-pembukaan-melaka/)
- [Forest Research Institute Malaysia — The legendary Melaka tree](https://www.frim.gov.my/quicklinks/the-legendary-melaka-tree/)
- [University of Malaya Museum — Port and Pottery](https://museum.um.edu.my/port-and-pottery-rediscovering-ancient-and-contemporary-ceramics-of-malacca)
- [UNESCO — Melaka and George Town](https://whc.unesco.org/en/list/1223/)
- [OpenStax World History — The Malacca Sultanate](https://openstax.org/books/world-history-volume-2/pages/2-2-the-malacca-sultanate)
- [MBMB — Melaka Sultanate Palace replica](https://www.mbmb.gov.my/en/tourism/history-places/melaka-sultanate-palace)

## Voiced edition
All 45 spoken cues are locally recorded Microsoft neural voiceovers (Singapore English Luna and Wayne, UK English Oliver and Hollie, Australian English William). The opening gesture unlocks Web Audio. Voice cues are automatically started when the narrator or NPC speaks; advancing, moving, muting, opening the journal or restarting cleanly stops the previous line. The founding scene's animal action is timed to its three narration lines. Captions remain visible with sound off. The six local `audio/*.mp3` files are required for voiceover; gameplay remains functional if audio is unavailable. No request to an external voice service is made during play.

The character art is procedural Pixelcore pixel geometry with individual role-specific clothing, faces, expressions, gestures and props. Each human character, the player, the hunting dog and kancil has a revised silhouette and motion.
