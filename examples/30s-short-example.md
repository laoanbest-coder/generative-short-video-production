# Worked example: a 30-second short

A complete run of the skill on one small brief, so you can see what the
inputs look like and what the deliverables are. All characters and details
are invented placeholders — supply your own reference images before you
generate.

## Brief

- **Story**: A night-shift baker has one loaf left at 3 a.m. A small delivery robot rolls in with the last ticket of the night. She hands him the warm loaf; he rolls out into the rain with it.
- **Duration**: 30 seconds, three 10-second segments.
- **Aspect ratio**: 9:16 vertical (1080×1920).
- **Style**: soft 3D, warm cream and amber tones, night bakery, gentle light.
- **Narration**: English, natural pace, mixed to −23 LUFS integrated.
- **Deliverable**: finished video plus a frame-check report.

## Characters (reference images required)

- **Mara, 30s, night-shift baker.** Flour-dusted apron over a dark sweater, hair in a low bun, tired but kind eyes. One front-facing full-figure reference image.
- **Pip, a knee-high delivery robot.** Rounded white body, one amber eye-light, a small cargo hatch on its chest. One front-facing full-figure reference image.

## Shot list

The fixed layout description is repeated in every prompt for the scene, so the shots cut together:

> Night bakery interior, warm overhead lamp, wooden counter in the foreground, 9:16 vertical, soft 3D, warm cream and amber tones.

| # | Time | Action (one per shot) | First reference | Narration |
| --- | --- | --- | --- | --- |
| 1 | 0–10 s | Mara slides the last loaf across the wooden counter. | Solo crop of Mara. | "Three in the morning. One loaf left, and the bakery is already quiet." |
| 2 | 10–20 s | Pip rolls in through the door, holding up a paper ticket. | Solo crop of Pip. | "Then Pip rolls in with the last ticket of the night — one loaf, one address, one person still awake." |
| 3 | 20–30 s | Mara places the warm loaf in Pip's chest hatch; Pip rolls out into the rain, amber eye-light glowing. | Solo crop of Mara for the handover, then solo crop of Pip for the exit. | "She wraps it twice, so it stays warm. Some deliveries are just bread. This one isn't." |

Chaining: shot 2 starts from shot 1's end frame (loaf on the counter, Mara's hand still on it); shot 3 starts from shot 2's end frame (Pip at the counter, ticket raised).

## Prop checks (five timestamps)

**The loaf** — must stay one whole loaf with a golden crust, sitting on the counter until Mara picks it up. Check at 2 s, 5 s, 8 s, 12 s, and 25 s. Reject the shot if a second loaf appears, the crust changes colour, or the loaf floats.

**The ticket** — a paper ticket reading exactly "No. 27" (the number is named in the prompt). Check at 12 s, 15 s, and 18 s. Reject the shot if the number changes, the ticket becomes a different object, or extra text appears on it.

**Text sweep** — read every word and number in each checked frame (bakery signs, the ticket, any labels). Any invented text is flagged, and the shot is fixed with a clean-tail cut or a re-roll of that single shot.

## Assembly

- Stitch the three segments in order; expect a small motion jump at each join.
- Add the narration after the silent cut holds. Total narration is about 75 words, roughly 29 seconds at a natural pace — do not speed it up to fit.
- Measure the finished duration after narration and report any overrun in seconds.
- Mix to −23 LUFS integrated and report the measured level.

## Delivery checklist

- [ ] `final.mp4` — 1080×1920, H.264 + AAC, 30 s, loudness measured and reported.
- [ ] Cover frame (first frame of shot 1, or the handover moment).
- [ ] Narration text as delivered.
- [ ] Check log: five-timestamp prop checks, ticket text verified, character frames compared against references.
- [ ] Disclosed flaws — for example: "Shot 2, frame at 14 s: the generator added a second loaf on the shelf behind Pip. Cut to the clean tail from 16 s; the extra loaf is not in the delivered cut." Flaws are listed, not hidden.
