# Review — Everyday Edit viral ad (1080×1920, 22.8 s)

## Story
| Time | Scene | Beat |
| --- | --- | --- |
| 0.0–2.9 | punch | POV caption ("behen kehti hai…") on frame 0 as the thumbnail; hit at 1.6 s → flash, shake, **NAHI!** stamp |
| 2.9–5.3 | kick | Whip-in; "phir bhi chupke se meri almari kholti hai 👀"; kick hit at 3.95 s → **ROUND 2 🥷**; dip to white |
| 5.3–7.2 | why | 7 looks hard-cut every 0.19 s under "kyunke yeh suits share nahi hote 💅" |
| 7.2–17.2 | deck | Swipe deck of the 7 Everyday Edit pieces (name, cut, price sticker), finger swipes on the first three, fan "7 looks. Zero sharing 😌", collapse into the profile picture |
| 17.2–22.8 | follow | Profile card, finger taps **Follow → Following ✓**, hearts, then the share driver "Ab tag karo apni behen ko 👇" held to the end |

## Checks
- `hyperframes check`: 0 errors.
- Remaining warnings, accepted:
  - `outside_safe_zone`: deck cards while they fly in/out (transient), and headline edges that cross only the YouTube Shorts / TikTok right-hand button column. Everything is inside the Instagram Reels safe area (the target platform).
  - `line_unread` on card 7's subtitle "Co-Ord Set" (0.9 s vs 1.05 s floor): the name above it is the read; the fan follows.
  - `container_overflow` (info) on the montage's scaled images: intended.

## Fixed during review
- Emoji font embedded (`assets/fonts/NotoColorEmoji.ttf`) so 🥺 👀 🥷 💅 😌 👇 😤 render in the MP4.
- All copy moved into the y 288–1248 band; hook S1 lengthened to 2.9 s so the 11-word caption reads.
- Card subtitles shortened; byline and card counters raised to ≥ 28 px.
- Whip-pans showed a black strip for one frame at each seam → whips now scale 1.4× while sliding, so the frame edge is always covered.
- Fan was clipped at both edges → spacing 104 px, scale 0.40.
- Follow card moved down 20 px so the "tag" headline does not touch it; finger and hearts retargeted to the button.

## Known limits
- The two Viral Hooks clips (School Girl Punch, Ninja Girl) are poster stills: the site's MP4 URLs return an HTML 404 page, so the hooks are freeze-frames given motion (punch-in, shake, flash). Swap `assets/hooks/*.jpg` for the real clips when available.
- No music bed (music generation quota was exhausted); SFX only. Add a trending sound in Instagram when posting.
