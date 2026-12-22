# Melaka: The River Remembers
A fullscreen, non-combat, educational pixel adventure from the traditional founding legend through the growth of the settlement, trade under the Melaka Sultanate, and the Portuguese capture of 1511.

## Play
Move with arrows or A/D, jump with Space, and press E to talk to NPCs or use objects. On touch screens, hold the directional controls and tap Interact. Press F or the fullscreen button to enter browser fullscreen where supported. The game already fits the entire viewport. The desktop tutorial disappears once you start moving; touch controls remain available on touch devices. Conversations appear in the lower story dock. Collect four journal records, review the historical sources, and replay.

## Chapters
1. Watch Parameswara's legendary encounter beneath the Melaka tree with the mouse-deer and hunting dog.
2. Help the fishermen and carpenter with material delivery in an early riverside settlement.
3. Meet the harbour master and merchants; gather trade stories and check evidence.
4. Preserve written accounts during the historical changes of 1511.

This is a fictional record-keeper's journey, with invented conversations and stylised architecture rather than a literal reconstruction. The founding story is explicitly identified as a traditional legend, not an independently established event. No combat is simulated.

## Files
- index.html — bundled playable build; eleven local audio packs provide the voiceover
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
All 80 spoken cues are locally recorded using Microsoft en-SG-LunaNeural, the same natural Singapore English voice as the reels. The opening gesture unlocks Web Audio. Voice cues are automatically started when the narrator or NPC speaks; advancing, moving, muting, opening the journal or restarting cleanly stops the previous line. The founding scene's animal action is timed to its three narration lines. Captions remain visible with sound off. The eleven local `audio/*.mp3` files are required for voiceover; gameplay remains functional if audio is unavailable. No request to an external voice service is made during play.

The character art is procedural Pixelcore pixel geometry with individual role-specific clothing, faces, expressions, gestures and props. Each human character, the player, the hunting dog and kancil has a revised silhouette and motion.

## The Missing Page story edition
The player is a fictional young record keeper investigating a grandmother’s torn journal. The four narrative fragments (Courage, Community, Exchange, Memory) are unlocked by:
1. Witnessing the mouse-deer legend, finding a fallen Melaka leaf, and distinguishing legend from established history.
2. Carrying a basket and rope to the carpenter and applying the practical lesson of raised timber floors.
3. Investigating two unlabeled cargo samples, consulting the corresponding merchants, and applying historical evidence reasoning.
4. Preserving both a written merchant account and a family's spoken memory in the 1511 chapter.

Four optional discoveries reward exploration and can be reviewed in the journal. Correct choices unlock new progress; wrong choices provide feedback without erasing progress. Inventory indicators, chapter fragment rewards and a completed-page reveal give the player a continuing goal. All conversations, the grandmother's journal and the player are fictional narrative devices, not asserted historical details.

The voiced edition now has 80 timed cues across eleven local MP3 packs (all freshly recorded with Luna). All scene and character art remains actual procedural Pixelcore geometry. Source and audio-generation scripts are included in the editable archive.
