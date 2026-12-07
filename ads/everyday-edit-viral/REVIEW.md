# Review — Everyday Edit viral ad (1080×1920, 28.2 s)

## Story
| Time | Scene | Beat |
| --- | --- | --- |
| 0.0–7.0 | punch | The full "Schoolgirl Throws Punches Toward Camera" clip plays. POV caption ("behen kehti hai…") is on screen from frame 0 as the thumbnail; fist hits at 0.65 / 1.65 / 2.9 / 3.95 / 5.05 s; **NAHI!** at 1.65, the sister asks again ("acha sirf ek dafa?" 🥹), **BILKUL NAHI! 😤** at 5.05 |
| 7.0–10.7 | kick | Whip-in; "Woman Kicks Bottle Off Punching Bag" at real speed (kick at 8.0 s), then a 0.4× slow-motion replay with a REPLAY tag and **ROUND 2 🥷** on the replay hit (9.67 s); dip to white |
| 10.7–12.6 | why | 7 looks hard-cut every 0.19 s under "kyunke yeh suits share nahi hote 💅" |
| 12.6–22.6 | deck | Swipe deck of the 7 Everyday Edit pieces (name, cut, price sticker), finger swipes on the first three, fan "7 looks. Zero sharing 😌", collapse into the profile picture |
| 22.6–28.2 | follow | Profile card, finger taps **Follow → Following ✓**, hearts, then the share prompt "Ab tag karo apni behen ko 👇" held to the end |

## Checks
- `hyperframes check`: 0 errors.
- Remaining warnings, accepted:
  - `outside_safe_zone`: deck cards while they fly in/out (transient), and headline edges that cross only the YouTube Shorts / TikTok right-hand button column. Everything is inside the Instagram Reels safe area (the target platform).
  - `line_unread` on card 7's subtitle "Co-Ord Set" (0.9 s vs 1.05 s floor): the name above it is the read; the fan follows.
  - `container_overflow` (info) on the montage's scaled images: intended.
  - `rotation_pivot_drift` on the deck cards as they fan out: they translate while they rotate, by design.
  - `line_unread` on the hook-1 caption slot: the checker reads both versions of line two as one block; each version is held long enough on its own (2.55 s and 4 s).

## Fixed during review
- Emoji font embedded (`assets/fonts/NotoColorEmoji.ttf`) so 🥺 👀 🥷 💅 😌 👇 😤 render in the MP4.
- All copy moved into the y 288–1248 band.
- Card subtitles shortened; byline and card counters raised to ≥ 28 px.
- Hook stills replaced by the real clips (see below).
- Whip-pans showed a black strip for one frame at each seam → whips now scale 1.4× while sliding, so the frame edge is always covered.
- Fan was clipped at both edges → spacing 104 px, scale 0.40.
- Follow card moved down 20 px so the "tag" headline does not touch it; finger and hearts retargeted to the button.

## Hook clips
- The viralhooks.org MP4 links return an HTML 404 page for every hook, so the clips were taken from the same library's mirror at video-hooks.socialbu.com (free MP4 downloads):
  - `assets/hooks/punch.mp4`: hook 129 "Schoolgirl Throws Punches Toward Camera" (Viral Hooks "School Girl Punch"), used whole (7.03 s), audio removed.
  - `assets/hooks/kick.mp4`: hook 137 "Woman Kicks Bottle Off Punching Bag". The original second pick, Viral Hooks "Ninja Girl", has no working file on either site. This clip plays at real speed (1.17 s), then a 0.4× replay (frame-interpolated), with the last frame held for 0.6 s. Audio removed.
- The clips play muted: the punch clip's own audio is a sustained track (possibly music), which is a licensing risk in an ad. Sound effects mark every hit instead.

## Known limits
- There is no music bed because music generation was out of quota. The video has sound effects only; add a trending sound when posting.
- Captions in both hook scenes sit low (y ≈ 1030–1220) so the faces at the top of the clips stay clear.
