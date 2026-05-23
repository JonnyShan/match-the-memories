# Match the Memories

Phone-format match-3 memory game. Tap pairs to play 3-second story-video segments.

## Play

```
python3 -m http.server 3003
# open http://localhost:3003/match-the-memories.html
```

## Stack

- Three.js r160 (importmap CDN)
- WebGL canvas overlay on background video element
- 10 AI-generated transparent-PNG charm sprites (5 pairs)
- Binary alpha via `alphaTest: 0.5` on `MeshBasicMaterial`
- EffectComposer + UnrealBloomPass + custom grade/vignette shader pass

## Mechanic

- 5 pairs of charms scatter on tropical sunset backdrop
- Match all 5 in 60 seconds
- Each match plays exactly 3 seconds of `forgotten-island.mp4`
- 5 × 3s = 15s = full story video

## Files

- `match-the-memories.html` — single-file game
- `forgotten-island.mp4` — story video background
- `assets/` — 10 transparent charm PNGs (candy, ornament, key, coco, leaf pairs)
