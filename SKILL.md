---
name: generative-short-video-production
description: Produce AI-generated short videos (30–120 seconds) with stable characters and verified props. Use when making a short generative video, or when fixing character drift, an action landing on the wrong character, a prop that changes mid-clip, or invented text appearing in a frame. Covers reference locking, single-action shots, frame-by-frame prop checks, continuity, narration, and loudness.
---

# Generative Short Video Production

## When to use this skill

Use it when the user asks to:

- Make a short AI-generated video (roughly 30–120 seconds) from a story, script, or idea.
- Fix a generated clip where a character's face, clothes, or proportions drift from the reference.
- Fix a shot where an action lands on the wrong character.
- Check or fix a prop that changes, floats, or appears at the wrong time.
- Remove or flag invented words, numbers, or labels the generator added to a frame.
- Assemble finished segments, add narration, and deliver a mixed video.

Do not use it for live-action shooting, long-form editing, or photorealistic VFX work — it is built for short generative clips.

## What you need before you start

Ask the user for these, or confirm the defaults in brackets:

- **Story**: one sentence per scene, each scene one action.
- **Characters**: one reference image per character (front-facing, full figure if possible). No reference, no generation — do not invent a character's look.
- **Duration**: total length in seconds [60]. Plan in ~10-second segments: most generators produce about 10 seconds per call, so a 60-second video is 6 segments stitched together. Expect small motion jumps at the joins.
- **Aspect ratio**: 9:16 vertical for phones, or 16:9 horizontal for desktop [ask].
- **Style**: one style reference (for example soft 3D, flat illustration, anime). Never mix styles inside one piece.
- **Narration**: voice, language, and a loudness target agreed first (for example −23 LUFS integrated for short-form). Write the narration to the natural speaking pace — never speed it up to fit the video.
- **Deliverable**: the finished video file plus a frame-check report.

## Workflow

### 1. Lock the references before you generate

- Treat uploaded reference images as the sole authority for how each character looks.
- Never redesign, simplify, beautify, or replace a supplied character with a different style.
- Compare each generated frame against the references for head size, face, expression, clothing, and colour before you accept it.
- Ask the user when a reference is ambiguous instead of inventing a new detail.
- A code-rendered or drawn version of a character is a separate option: use it only when the user approved that style for the piece.

### 2. Give each action to one character

- When one character performs a single action, use a solo crop of that character as the **first** reference image for the shot.
- Use a group lineup as the first reference only for group shots where no single character acts alone.
- If an action lands on the wrong character, retry with the solo crop first. Rewording the prompt alone is an unproven fix — test it against the solo-crop result.
- If a combined shot keeps assigning actions to the wrong character, break it into single-action retries, one action per shot.
- For a partial-cast shot where a full group image crowds the frame, offer a cropped lineup instead.

### 3. Check props and generated text frame by frame

- Check a small prop at five timestamps across the clip (roughly 1/5, 2/5, 3/5, 4/5, and near the end) before you accept the shot.
- A prop must stay exactly as introduced until the story beat that changes it: unwrapped, broken, eaten, or held only when the story says so. Reject props that float, morph, or appear early.
- For a close-up of a small object with identifying detail (a coin, a ticket, a label), name the exact detail in the prompt — year and denomination for a coin, for example — and check that it stays fully solid and unchanged in every checked frame. Example: a coin lying flat and untouched in an open palm stays clean; a coin that floats or changes is rejected.
- Read every word and number the generator adds to a frame. Flag any invented text, figure, or label to the user — generators habitually add fake signs, labels, and prices.
- If a shot is flawed but its tail is clean, cut to the verified-clean tail instead of re-rolling the whole shot. Do not re-roll the same action more than three times when the generator keeps making the same mistake — change the approach instead (a simpler action, different framing, or a clean-tail cut).

### 4. Keep continuity and sound consistent

- Use the same fixed layout description in every prompt for a scene (same setting, same camera framing, same character positions), so shots cut together.
- Chain each segment from the previous shot's end frame, so motion and placement continue across the join.
- After narration is added, measure the finished duration and report any overrun with the exact seconds. If the video runs long, trim shots or shorten copy — do not speed up the narration.
- Calibrate the mix to the agreed loudness target and report the measured level in the delivery.
- If dialogue or narration is still undecided, build a silent cut first and add voice and subtitles only after the visuals hold.

### 5. Deliver and disclose

Deliver:

- The finished video (state format, resolution, duration, and measured loudness).
- A per-segment check note: which frames were checked, what was fixed, and what was cut to a clean tail.
- A list of generator habits you could not fix, so the user can judge them — for example fake text on packaging, background animals or objects the generator keeps adding, or blur-filled edges on wide shots. Do not hide flaws; disclose them plainly.

## Edge cases

- **No reference image supplied**: stop and ask for one. Do not generate a character from a text description alone and then try to keep it consistent.
- **User wants a style change mid-piece**: treat it as a new piece. Restyle every shot, or keep the old style — never mix.
- **Generator refuses a shot**: do not fake the missing shot or fill it with an unrelated clip. Report the gap and offer a rewritten shot.
- **Text in the frame is wrong but the motion is good**: keep the motion and fix the frame (clean-tail cut, crop, or re-roll the single shot) — do not accept wrong text silently.
- **Audio and video lengths disagree after assembly**: re-check sample rates and filter delays before re-encoding; do not stretch or squeeze audio to force a fit.
- **The user has no video tool yet**: this skill is the workflow, not the tools. It works with whatever video generator, voice tool, and editor the user already has — name the tools in the delivery so the next run can repeat them.
