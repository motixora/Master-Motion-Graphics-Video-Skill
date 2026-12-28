---
name: mtx-2-0-updated
description: MTX 2.0 updated v4.0.0 — MTX Motion Graphics Video 2.0 Updated. Bangla motion-graphics videos fully automatic 'use this skill': 12 agents auto-connect, editor system (beat map, dark glass/paper alternate, word cues, ghost rows, counters), reference-grade layout, never repeat topic, 10-times verification + self-improvement loop.
---

---
name: master-motion-new
description: Master Motion New — one-file video-making system for this chat/folder only, mixing Remotion skills, HyperFrames, claude-video (watch), FFmpeg, and a thumbnail-generator skill. Use only in this chat and its Drive folder to plan, build, QC, render and package motion-graphics videos with thumbnails.
version: 4.0.0
created: 2026-12-28
---

# master motion new

## 0. The isolation rule (read first, always)

- This system is **new and separate**. Do not import rules, styles, branding,
  schedules or habits from any previous skill or previous work.
- It is used **only in this chat** and its Google Drive folder **master motion**,
  which contains exactly: this file's sibling skill file, `thumbnails/`, `Videos/`,
  and this file, **master motion new**.
- This is the **only** system file for this chat. Do not create another system
  file; improve this one in place and keep its name.
- Final videos go to Drive `Videos/`, final thumbnails go to Drive `thumbnails/`.
- Never claim a video, thumbnail, render or upload exists until the actual file
  or Drive/YouTube result confirms it. Verify specs from the output file itself.
- Never guarantee views/viral/CTR. Build the strongest honest package, measure,
  improve. Title, thumbnail and opening must promise only what the video delivers.
- References are for technique study only. Never copy another creator's footage,
  text, design, logo or layout. Use original, licensed or public-domain assets;
  real app/company logos only as official, unaltered marks when that app/company
  is actually being shown/named.

## 1. What was mixed into this file (sources, learned 2026-12-28)

| Source | What it really is | What this system takes from it | License |
|---|---|---|---|
| Remotion skills — github.com/remotion-dev/skills | 14 agent skills for React-code video | Frame-based animation, scene sequencing, captions JSON, Studio preview, still-render thumbnails, render discipline | Remotion: free for individuals and organisations up to 3 people; larger companies need a Company License |
| HyperFrames — github.com/heygen-com/hyperframes | HTML/CSS/JS-native video framework, Apache 2.0 | Declarative HTML timeline, one scene per sub-composition, deterministic seekable animation, lint/check/snapshot before render, registry-first blocks, format-aware delivery | Apache 2.0 (hosted Studio is a separate commercial product) |
| claude-video zip — `watch` skill v0.3.2 | Video watching/analysis: URL or file → timestamped frames + transcript | Reference study and QC evidence: scene/keyframe frame selection, real timestamps, transcript-cue frames, dedupe | MIT |
| FFmpeg zip — FFmpeg 9.1 source | The encode/edit/QC engine; system ffmpeg/ffprobe 9.1 already installed | Trim/concat/transitions, captions burn-in, loudness, silence/scene detection, frame grabs, delivery encode, spec verification | Mainly LGPL v2.1+; GPL parts/external libs make distributed binaries GPL; using the CLI to render our videos is fine |
| thumbnail-generator v2.0.0 — github.com/jsath/claude-skills | Free thumbnail compositing skill (Python + Pillow) | Text-free plate + real face + 1–3 words + official logos composited by code; small-size QC | MIT |

Installed for this chat under `~/workspace/master-motion-new/skills/` — 26 skills:
Remotion (14): remotion-best-practices, remotion-create, remotion-markup,
remotion-studio, remotion-render, remotion-captions, remotion-elements,
remotion-maps, remotion-interactivity, remotion-multimedia, remotion-saas,
remotion-docs, remotion-license, remotion-upgrade.
HyperFrames (10): hyperframes, hyperframes-cli, hyperframes-registry, media-use,
reverse-any-video, style-sampling, figma, slideshow, remotion-to-hyperframes,
agent-wrapped.
Plus: watch, thumbnail-generator.
Learning notes (full detail) are appended at the end of this file as Appendices A–E,
so this one file contains everything learned. Nothing important lives only elsewhere.

Known gaps, honestly: `yt-dlp` is not installed yet, so `watch` URL downloading
needs it first (local files work for frames). HyperFrames/Remotion project
dependencies are installed per project when a video is actually built, not before.

## 2. The mixed system in one picture

```
IDEA / REFERENCE
  └─ watch (frames + transcript, real timestamps) ──► what actually happens, scene by scene
SCRIPT (one promise, hook first) ──► VOICE ──► word timings ──► CAPTIONS (JSON/SRT)
STORYBOARD (scene list: time, voice line, on-screen text, visual, motion, sound)
BUILD — pick ONE engine per video:
  ├─ Remotion (React code, frame = function of frame number)
  └─ HyperFrames (HTML/CSS/JS, paused seekable timeline, data-attribute timing)
PREVIEW (Studio / browser) ──► frame snapshots ──► fix ──► only then RENDER
FFmpeg POST: trim/concat, captions if needed, loudness -14 LUFS, encode, faststart
THUMBNAIL: still from the same composition OR thumbnail-generator composite
QC GATE (watch contact sheet + ffprobe + black/freeze/silence checks)
DELIVER: video → Drive Videos/ · thumbnail → Drive thumbnails/ · title + hashtags
```

One promise drives three surfaces: the opening hook, the title, and the
1–3 thumbnail words — same promise, no word-for-word repetition.

## 3. Choosing the engine (decide before building, never mix mid-video)

Choose **Remotion** when:
- The video is component-heavy: reusable cards, charts, maps, data-driven scenes,
  props/variables generating many variants from one composition.
- Precise React state/logic per frame is needed, or a React component library exists.
- Captions from word-timing JSON, elements/registry components, Studio editing.

Choose **HyperFrames** when:
- An agent writes scenes directly as HTML/CSS/JS; no React, no build step.
- The design is web-like: landing-page layouts, overlays, slideshows, HTML blocks
  from its ~450-block registry (transitions, captions, charts, overlays).
- Transparent overlays (WebM/MOV), PNG sequences, or many output formats are needed.

Both share the same core idea — headless Chrome seeks a deterministic timeline
frame by frame, FFmpeg encodes and mixes audio — so scene list, timing plan and
caption format stay identical whichever engine is chosen. A migration skill
(remotion-to-hyperframes) exists if a project must move; port frame-checked,
never by eye.

## 4. Production pipeline (every video, in order)

### Step 1 — Brief in one line
Topic, viewer, promise, format (vertical 1080×1920 / wide 1920×1080 / square),
target duration, voice (own recording or AI — never claim AI voice is human),
CTA. If a reference video is given, study it with `watch` first (Step 2) and
write down technique only: scene rhythm, text size, motion type, sound cues.

### Step 2 — Watch / reference study (claude-video)
- Local file: frames + transcript on this machine. URL: needs yt-dlp; captions
  first, transcription only as fallback. Private video stays local-engine.
- Frame budget by duration, scene detection first, keyframes for speed,
  timestamps always real (never guessed), duplicate frames removed.
- Output used as evidence: scene list with timestamps, spoken lines, on-screen
  text moments. Transcript alone never proves a visual fact — look at frames.

### Step 3 — Script
- Hook first: first frame already shows the promise; first line states the
  tension/result, never a greeting or logo intro.
- One idea per line, one line per scene. Short spoken sentences, written for
  the ear, read aloud before building. Numbers/names get extra reading time.
- Open a loop early, rehook in the middle, pay off every loop opened.
  Ending line/frame may rhyme with the opening for replay.
- Mark in the script: accent words, logo/app naming moments, sound cues.

### Step 4 — Voice and word timings
- Voice before animation wherever possible. Extract word timings
  (transcribe/SRT import) into caption JSON: each word = text, startMs, endMs.
- Captions stay bound to their clip so trims/speed changes keep sync.
- Clean voice with FFmpeg if needed: highpass, gentle compression, noise
  reduction; extract mono 16 kHz audio for transcription.

### Step 5 — Storyboard / scene list
One row per scene: start–end time, voice line, on-screen headline (few words),
hero visual, motion in/out, transition, sound. One hero element per scene;
everything else supports it. New visual beat every few seconds in short video;
hold a finished scene long enough to read it.

### Step 6 — Build (engine rules that apply to both)
- **Deterministic, frame-based animation.** Everything visible is a function of
  frame/timeline time. No wall-clock time, no unseeded randomness, no timers,
  no infinite repeats. Same input → same frames → same video.
- Remotion: animate from the current frame with interpolate + clamp and
  bezier/spring easing; CSS animation does not render correctly — never use it
  for scene motion. Scale moves use perceptual scale so growth looks even.
- HyperFrames: one paused timeline per composition, registered by id, seeked
  frame by frame; timing declared with data attributes (start, duration,
  track); animate transforms, not layout; never tween display/visibility on a
  clip (animate a child); never play/pause/seek media elements directly.
- All timing computed from fps (seconds × fps = frames), so fps changes stay correct.
- Layout: one focal point, generous negative space, safe areas respected
  (at 1080 wide: ≥80 px sides, ≥100 px top/bottom; HyperFrames title-safe 80%,
  action-safe 90%). Headline large (≥~84 px at 1080 wide), support text ~44 px.
  Nothing essential under platform UI (top bar, bottom caption/CTA zone,
  right icon column on vertical).
- Easing: entrances ease-out with a gentle settle, exits ease-in and slightly
  faster; small anticipation before a big move; follow-through on secondary
  parts (shadow, label, glow) so nothing stops all at once; slight overshoot
  only for playful pops. Never linear for discrete events, never the identical
  curve/timing three times running.
- Transitions motivated: morph, match-cut, mask reveal, whip/blur punch —
  chosen because the story connects, not decoration. Registry/elements first:
  reuse a proven block/component before hand-building a named visual.
- Assets: images/video/audio in the project assets/public folder, relative
  paths; fonts bundled or declared to local files. Official logos unaltered,
  large and clean, appearing at the exact moment they are named.
- Variables/sub-compositions: one scene per file/component, swappable
  copy/media/colours — one template becomes many videos.
- Never overwrite the user's manual edits without asking.

### Step 7 — Captions on screen
- Synced to the spoken word, never to guessed scene times. Short chunks
  (2–5 words), max two lines, bold, high contrast, one accent colour for the
  active/key word, inside safe zones, readable with sound off.
- Caption style is chosen per video in the brief and kept consistent;
  readability at phone size is the test, not beauty at full size.

### Step 8 — Sound
- Voice always clearest; music ducked under voice (sidechain compression),
  recovering in pauses. Small consistent SFX palette: whoosh = move/cut,
  pop = appears, click = UI action, riser = before reveal, impact = landing.
  Mark important moments only — a sound on every cut exhausts viewers.
- Silence is a tool before a payoff. Final loudness about −14 LUFS,
  true peak ≤ −1.5 dB, measured two-pass with FFmpeg loudnorm.

### Step 9 — Preview and frame QC (before any render)
- Preview first (Remotion Studio / HyperFrames browser preview + lint/check).
  Render only when the preview is right and the user wants the render.
- Snapshot frames: first frame, each scene peak, caption moments, last frame.
  Check with a human eye: text inside frame, nothing cut off, logos inside
  their cards, captions synced, hero readable at phone size, mute test passes.
- Fix only the broken scene; surgical edits, never rebuild everything for
  one small change.

### Step 10 — Render
- Remotion render or HyperFrames render to MP4 for delivery; MOV/WebM for
  transparent overlays, PNG sequence for compositing handoff, GIF only for
  short silent previews. Default vertical master: 1080×1920, fps as briefed
  (30 or 60), high-quality preset.
- Still render of the hero frame is saved at the same time for the thumbnail.

### Step 11 — FFmpeg post and delivery encode
- Trim accurately with re-encode (stream-copy only on keyframes), concat
  same-codec parts with the demuxer, mixed sources with the concat filter.
- Transitions xfade/acrossfade need identical size/fps/format and correct
  cumulative offsets. Speed via setpts + atempo together.
- Vertical conversion: scale + pad, or blurred-background fill; overlay
  watermark/logo with margin; chromakey for green-screen; colour finish
  restrained (eq/curves/LUT, denoise, sharpen, vignette — if you notice the
  effect, it is too strong).
- Captions burn-in with libass subtitles/ASS when the platform needs it;
  soft subtitles (mov_text) when it does not.
- Delivery encode: libx264, CRF ~18, yuv420p, AAC 192k, +faststart.
  Verify width/height/fps/duration/audio from the finished file with ffprobe.

### Step 12 — Thumbnail (always, with every video)
Two routes, same rules:
1. Still render from the video's own composition (style matches first frame).
2. thumbnail-generator composite: text-free background plate (generated or a
   blurred/darkened real frame) + real face cutout + words + official logos,
   composited by code — never AI-generated text (misspells) or AI face
   (wrong person).
Rules: canvas 1280×720 for wide, 1080×1920 cover for vertical; design for the
168 px phone view and check at 168/320 px; 1–3 words (5 absolute max), huge,
solid colour blocks hugging letters; face/object fills a third to half the
frame; one focal point, three elements maximum; thumbnail complements the
title, never repeats it; show the result, hide the how; keep corners and
platform-UI zones clear; each thumbnail visibly different from the last few.
Keep every version until the user picks one; layout described in a file so
tweaks are re-runs, not redesigns.

### Step 13 — Package and deliver
- Title: the searched/promise phrase early, one honest hook, complements the
  thumbnail. Description first lines answer the video; 2–3 honest hashtags.
- Save video to Drive `Videos/`, thumbnail to Drive `thumbnails/`, with clear
  names (topic + date). Report: Done + time, title, video link/file,
  thumbnail, hashtags. Never report Done for a failed/blocked render or upload.

## 5. QC gate (all must pass before delivery)

- [ ] First frame settled, promise readable in 1 second, mute test passes
- [ ] Hook in first 2–3 seconds; loops opened are loops closed
- [ ] Every scene: one hero, text inside safe area, nothing clipped/overlapping
- [ ] Animation frame-based and deterministic; easing present, no linear robotic moves
- [ ] Captions word-synced, readable at phone size, inside safe zone
- [ ] Real logos official, unaltered, at naming moment, inside their card/frame
- [ ] Voice clear over music; loudness ≈ −14 LUFS, peak ≤ −1.5 dB
- [ ] No black/frozen segments, no long silence gaps (FFmpeg detect checks)
- [ ] Contact sheet reviewed start/middle/end; specs verified by ffprobe
- [ ] Thumbnail readable at 168 px, 1–3 words, complements title, honest
- [ ] Sensitive details (ID, phone, OTP, password, bank) blurred/masked everywhere
- [ ] Files saved to Drive Videos/ and thumbnails/; links verified

## 6. FFmpeg quick patterns (verified on system FFmpeg 9.1)

- Probe: `ffprobe -v error -print_format json -show_format -show_streams in.mp4`
- Black/freeze QC: `ffmpeg -i in.mp4 -vf "blackdetect=d=0.5:pix_th=0.10,freezedetect=n=-60dB:d=2" -f null -`
- Silence: `ffmpeg -i in.mp4 -af silencedetect=noise=-40dB:d=0.5 -f null -`
- Frame grab: `ffmpeg -ss 3.5 -i in.mp4 -frames:v 1 -q:v 2 frame.jpg`
- Scene frames: `-vf "select='gt(scene,0.4)',showinfo" -fps_mode vfr`
  (FFmpeg 9 name; older versions use `-vsync vfr`)
- Contact sheet: `-vf "fps=1,scale=270:-1,tile=6x10"`
- Representative thumbnail frame: `-vf "thumbnail=100,scale=1280:720" -frames:v 1 thumb.jpg`
- Accurate trim: `-ss START -to END -i in -c:v libx264 -c:a aac out.mp4`
- Concat: `-f concat -safe 0 -i list.txt -c copy` (same codec) or concat filter
- Vertical pad: `scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2`
- Transcription audio: `-vn -ac 1 -ar 16000 -c:a libmp3lame`
- Delivery: `-c:v libx264 -preset medium -crf 18 -pix_fmt yuv420p -r 60 -c:a aac -b:a 192k -movflags +faststart`
- Filter help when unsure: `ffmpeg -h filter=<name>` — check, never guess options.
- Gotchas: split/asplit before reusing a stream; xfade inputs identical
  size/fps/format; single-pass loudnorm can pump — measure, then apply;
  drawtext/subtitles paths need escaping, prefer relative paths.

## 7. Watch quick patterns (reference/QC)

- Preflight: `python3 ~/workspace/master-motion-new/skills/watch/scripts/setup.py --json`
- Watch: `python3 ~/workspace/master-motion-new/skills/watch/scripts/watch.py "<URL-or-path>" --question "<question>"`
- Choose engine deliberately: local keeps media on this machine; cloud engines
  send media to that provider. No silent switching. Cookies opt-in only.
- Cite timestamps from frames; state partial/missing evidence honestly.

## 8. Troubleshooting

- Render differs from preview → non-deterministic code (wall-clock, random,
  timers, CSS animation in Remotion, layout tween in HyperFrames). Make every
  value a function of frame/timeline time.
- Captions drift → captions not bound to clip/word timings; rebuild from voice
  timings, never nudge by eye.
- Freeze frame at trim start → stream-copy trim off-keyframe; re-encode trim.
- Thumbnail unreadable small → fewer words, bigger subject, stronger contrast;
  re-check at 168 px, not full size.
- yt-dlp 403/broken → update yt-dlp, retry once; do not cycle cookies or
  disable TLS. URL watching needs yt-dlp installed first.
- Audio pumping/uneven → two-pass measured loudnorm; duck music with
  sidechain instead of lowering everything.

## 9. Credits and licenses (keep with this file)

Remotion skills (remotion-dev/skills; Remotion license terms above) ·
HyperFrames (heygen-com/hyperframes, Apache 2.0) · watch / claude-video
(Bradley Bonanno, MIT) · FFmpeg (LGPL/GPL as above) · thumbnail-generator
(jsath/claude-skills, MIT). This file is an original synthesis of techniques
learned from those sources on 2026-12-28; their skill texts remain theirs.


## 10. Brought in from before — ONLY these three (user permission, 2026-12-28)

The user explicitly allowed bringing in only the colour grading, the
background colour, and the video-topic rule from before. Nothing else from
any previous skill/work is imported into this system.

### Background colour
- **Sky blue and white** soft stage in every video: white centre, soft light
  sky-blue glow/gradient at the edges (light sky blue, never dark blue),
  very faint large blob/leaf outlines in the corners, clean empty centre.
- Dark headline text; one accent word in sky blue, underlined. Small
  sparkle/ray marks may sit around the headline; a small letterspaced
  micro-label may sit above it. Rebuilt originally every time — never copy a
  reference background asset exactly.

### Colour grading
- Clean, light, polished grade: bright white centre, gentle sky-blue edge
  glow, dark readable headline, sky-blue accent, restrained saturation so
  text and real logos stay crisp and true-coloured at phone size.
- Finishing stays subtle (gentle contrast/vibrance, soft shadow under cards,
  no heavy filters, no muddy mid-tones, no generic blue/purple AI gradient).
  If a grading effect is consciously noticeable, it is too strong.
- Thumbnail uses the same sky-blue-and-white grading so thumbnail, first
  frame and video match as one identity.

### Video topic rule
- Choose **uncommon, genuinely useful topics**: things few people know, that
  people actually search for on YouTube but cannot find a good video for.
- Always check YouTube first. Drop common topics everyone has already made.
  Never fact/trivia, funny-story/comedy, myth, or entertainment filler.
- Strongest pattern: personal risk + self-check on an app/ID/account almost
  everyone has (money, account safety, phone/SIM/NID-type risks), with a
  specific number or time in the title, explained clearly step by step.
- Never repeat a topic already done; make the better, more specific version
  only if the searched question is still unanswered.
- Honest payoff: the video must fully answer the searched question it promises.



## 11. Everything else a video needs (user instruction, 2026-12-28)

Added at the user's instruction on top of Section 10: background colour,
colour grading, topic, **YouTube SEO**, and everything else needed to make
and package a video. Still no old branding, channel name, watermark or
schedule is imported unless the user says so.

### Hook and retention
- First 2 seconds: motion + voice + big text together. No greeting, no logo
  intro, no silence. Open with the viewer's own risk/question and a specific
  number or time ("২০০ ডিজিট?!", "৩০ সেকেন্ডে চেক করুন").
- One promise only; hook, title and thumbnail words complete each other and
  never repeat each other word for word.
- A new visual beat every 2-4 seconds: number card, step card, real logo,
  screen/mockup, before/after, checklist tick. No static-photo scenes.
- Mid-video open loop ("শেষ ধাপটা না জানলে মিটার লক হতে পারে"), payoff
  fully delivered, ending that loops back to the hook or asks for save/share.
- Honest clickbait only: the video must answer exactly what title/thumbnail
  promise. Never guarantee viral; build the system that earns the chance.

### Script and voice
- Simple Bangla, short spoken lines, one idea per line/scene, numbers spoken
  clearly, steps in order, warning before the risky step.
- Voice before animation; captions timed from the actual voice. Natural,
  human-feeling voice; AI voice is never claimed to be human.
- Captions: big, bold, readable at phone size, inside safe areas (clear of
  platform buttons/description zone), word/phrase highlight in sky blue,
  dark text on the light stage or white text with dark outline where needed,
  never covering the hero visual or a logo.

### Visuals, logos, privacy
- Show the real logo/image of anything named — Apple, any app, company,
  product, service, bank, operator or institution — at the exact moment it
  is named in voice or text (user rule, 2026-12-28: if it has a logo or an
  image, show that logo/image). Large on a clean tile, sliding in smoothly,
  holding about 2 seconds, leaving cleanly. A drawn substitute, emoji or
  generic icon is not enough; if the real logo/image truly cannot be shown,
  do not fake it — say so in the delivery note.
- Phone/UI mockups look real and normal-sized; all inner text/logos stay
  inside the bezel. Icons properly drawn, never crude or AI-looking.
- Blur/mask always: NID, personal ID, phone number, OTP, password, PIN,
  bank/account details, IMEI, meter/customer numbers — on screen and
  thumbnail. Use clearly fake sample numbers.
- Smooth deliberate transitions, anticipation -> action -> settle, no abrupt
  frame jumps, no blinking/shadow fluctuation, first frame settled and
  readable (it doubles as the cover if a custom thumbnail cannot be set).

### Thumbnail system
- Every video ships with a thumbnail in the same sky-blue+white grading.
- 1-3 huge words or one huge number, one hero object/face/logo, strong
  contrast, readable at 168px wide, curiosity gap that the title completes.
- Check thumbnail + title together at small size before delivery; if either
  needs explaining, redesign.

## 12. YouTube SEO and packaging

- Keyword first: research what people actually search (YouTube search
  suggestions, related searches, news demand) in Bangla and Banglish; check
  how many/good existing videos answer it (Section 10 topic rule).
- Title: searched phrase + question/risk + specific number/time, front-load
  the keyword, keep it short enough to read whole in the feed, one emoji at
  most, #Shorts only for Shorts. Write 3 title options, pick the clearest.
- Description: first 2 lines restate the searched question and the answer
  promise with the main keyword; then step summary, important numbers/
  hotlines, source/official link where relevant, and 3-5 hashtags.
  Never put download links or private details in a description.
- Hashtags: 3-5, mixing topic, problem and audience tags in Bangla/English;
  no hashtag stuffing. Tags/keywords: searched phrases and close variants,
  minor weight, never keyword spam.
- Packaging check before upload: topic searched? title+thumbnail complete
  each other? first 2 seconds deliver the promise? payoff honest? captions
  readable muted? Then upload with title/description/hashtags set, custom
  thumbnail added where the account allows, AI-content disclosure answered
  honestly, not-made-for-kids set correctly, and the published link verified
  before reporting Done.
- After publishing: watch viewed-vs-swiped, average percentage viewed,
  shares/saves/comments and search terms; record what worked in the video's
  saved files (Section 13) and feed it into the next topic/title/thumbnail.
  Fix the system from data, not from guesses.

## 13. Save every video's pieces in separate files (user rule, 2026-12-28)

With every video, save each piece as its own separate file, named with the
same video slug so they stay together, each in its own separate folder
inside the Drive **master motion** folder (user rule, 2026-12-28: whatever
belongs in a folder goes in that folder):
- video -> **Videos** (`14-o8m7hbMzirCYw1sHS21cfIYXSrrZ-i`)
- thumbnail -> **thumbnails** (`1iq7yU1nhCbRTcyVbA-PE5bTVEjfgsxok`)
- topic file -> **Topics** (`1W8U3XpNQTqy_OC31in3W_6wHxHIoRvBh`)
- title file -> **Titles** (`1lwFFk_OOc9GrtLe06csYkPyqkmp5Qgqw`)
- script file -> **Scripts** (`1NdruoH7n-c_NgY1OgG8PpkVr9wdgHiTP`)
- description/hashtags file -> **Descriptions** (`1A4favanYm77jd6DrVDQpks5vxXWM-t6J`)
- SEO file -> **SEO** (`1Z8XVY12ka5cg2IqFEo_nylgEUMiWc7Ih`)
- every real logo/image used in a video -> **logo** (`1Lw04CiQHmmw8d5OoQIIELxadlm4zNxnZ`), saved there so it can be reused; name it after the app/company (e.g. `bkash-logo.png`)

- `<slug>-topic.txt` — topic, why it was chosen, search/competition check
- `<slug>-title.txt` — chosen title plus the other title options
- `<slug>-description-hashtags.txt` — full description, hashtags, tags
- `<slug>-script.txt` — final voiceover script, line by line
- `<slug>-seo.txt` — keywords, searched phrases, packaging notes, and later
  the published link + analytics notes

One video = video file + thumbnail file + these separate text files, every
time, verified in Drive before reporting Done.



## 14. Clickable thumbnail — full system (user instruction, 2026-12-28)

The thumbnail must earn the click on its own, even from a viewer who does
not care about the topic yet. Build it with the video, never as an afterthought.

- **One idea, three elements max:** one huge number or 1-3 huge words, one
  hero (real logo, meter/phone/object, or expressive face), one tension cue
  (question mark, red circle/arrow, before/after split, warning sign).
- **Curiosity gap:** thumbnail shows the problem/number, title names the
  searched question; together they promise, separately neither repeats the
  other. Never put the full title text on the thumbnail.
- **Patterns that work:** personal-risk question ("আপনারটা ঠিক আছে তো?"),
  big specific number ("২০০ ডিজিট?!"), mistake warning ("এই ভুলটা করবেন না"),
  before/after, real logo + one danger word, checklist with one red cross.
- **Design rules:** sky-blue+white grading (Section 10), dark huge text with
  one sky-blue underlined/accent word, hero object large (at least 40% of
  frame height), strong contrast, no small text, no clutter, no fake/AI face,
  no misspelled text — composite text and real logos in code (thumbnail-
  generator method), never trust generated text.
- **Sizes:** vertical cover 1080x1920 for Shorts; also export 1280x720 when a
  long/wide version is needed. First video frame uses the same design so the
  cover works even where a custom thumbnail cannot be set.
- **Small-size test (mandatory):** view at 168px and 320px wide next to the
  title. If the number/words and hero are not instantly readable, or the
  click reason is not obvious in one second, redesign before delivery.
- **Honesty:** thumbnail must match the video payoff exactly; no fake
  screenshot, fake balance, fake logo or exaggerated claim.

## 15. Companion file

This skill file works together with the **instruction** file in the same
Drive **master motion** folder. Give both files to any new chat/AI: the
instruction file explains what to do and in what order; this file is the
full skill it must follow.



## 16. Folder structure and logo in documents (user instruction, 2026-12-28)

Inside the Drive **master motion** folder, each system file lives in its own
folder, like Videos/thumbnails:
- **skill** folder (`1Pn2kFP2y0VmXqqOgY4m8R7Ujcc_E28s3`) -> the latest
  updated **skill** file (this system)
- **instruction** folder (`1t49Dy6nPcK8K29WgVPBleCeyXrrsbnQ-`) -> the
  **instruction** file in TXT format
- **PDF** folder (`1uHRGZxy5jTcSYUdLpznChY6W1aHIlJOX`) -> the **PDF** guide
- plus Videos, thumbnails, Topics, Titles, Scripts, Descriptions, SEO, logo

The PDF guide and any document made from this system must carry the Master
Motion / YouTube channel logo (sky-blue M tile with black play triangle,
saved in the logo folder as `master-motion-logo.png`) on its cover.
Keep this skill file updated whenever the user adds a rule, so the skill
folder always holds the latest version.


---

# Appendices — full learning notes (nothing learned is lost)

---

## Appendix A — Remotion skills learning note

> Update: Installed after user approval 2026-12-28: 14 skill folders copied to skills/ and verified.

# Remotion Skills — শেখা নোট (শুধু এই চ্যাটের নতুন সিস্টেমের জন্য)

Source: https://github.com/remotion-dev/skills.git
Cloned (shallow, reading only) at: `~/workspace/master-motion-new/sources/remotion-skills`
Version দেখা গেছে SKILL.md গুলোতে: 4.0.551

> ⚠️ Security note: clone করার পর execution-risk check এই content-কে flag করেছে।
> তাই skill folder গুলো `~/workspace/master-motion-new/skills/`-এ copy/install করা হয়নি,
> কোনো install script/command চালানো হয়নি, আর repo-র exact command এখানে copy করা হয়নি।
> Copy/install করতে হলে user-এর স্পষ্ট অনুমতি লাগবে। এই নোট শুধু text পড়ে বানানো।

## License
- এই skills repo-র root-এ আলাদা LICENSE file পাওয়া যায়নি (README + package.json আছে)।
- Remotion নিজে: ব্যক্তি (individual) এবং সর্বোচ্চ 3 জনের organization-এর জন্য free।
  এর বড় company হলে Company License লাগে (remotion-license skill অনুযায়ী)।
- Repo-টা Remotion monorepo থেকে generated; সরাসরি এখানে change করলে overwrite হয়ে যাবে।

## ভিতরে যেসব skill আছে (মোট 14টা)
1. `remotion-best-practices` — সব skill-এর router; কোনটা লাগবে বুঝতে না পারলে এটা।
2. `remotion-create` — নতুন project / composition তৈরি।
3. `remotion-markup` — React markup দিয়ে video বানানোর মূল নিয়ম (সবচেয়ে বড়; ভিতরে timing, transitions, audio, images, fonts, effects, 3D, maps, FFmpeg ইত্যাদি আলাদা ফাইল)।
4. `remotion-studio` — preview দেখা (Studio), timeline markers।
5. `remotion-render` — video / still render, transparent video, OpenTimelineIO export।
6. `remotion-captions` — caption তৈরি (transcribe / SRT import) ও দেখানো।
7. `remotion-elements` — তৈরি reusable component (Element) খুঁজে বসানো।
8. `remotion-maps` — map animation, route, marker, 3D flyover।
9. `remotion-interactivity` — Studio-তে element select/edit করা যায় এমন করে code লেখা।
10. `remotion-multimedia` — browser-এ audio/video metadata (duration, dimensions)।
11. `remotion-saas` — Remotion দিয়ে app/SaaS বানানো, Player, cloud rendering।
12. `remotion-docs` — Remotion docs খুঁজে পড়া।
13. `remotion-license` — license তথ্য ও কেনা।
14. `remotion-upgrade` — Remotion ও dependency upgrade।

## Install / use করার উপায় (README অনুযায়ী, সাধারণভাবে)
- Remotion project থাকলে: Remotion CLI-র skills add সুবিধা দিয়ে।
- Remotion না থাকলে: আলাদা `skills` CLI দিয়ে এই repo থেকে, অথবা GitHub CLI দিয়ে।
- নতুন project বানানোর সময়ও skills যোগ করার option আসে; prompt ছাড়া সব skill নেওয়ার flag আছে।
- Install-এর পর agent-কে `/remotion-create`, `/remotion-captions` এভাবে ডেকে কাজ বলা যায়।
- Requirements: Node.js + Git; project scaffold করলে dependencies install হয়।

## মূল technique / নিয়ম যা শিখলাম
1. **Video = code (React):** প্রতিটা frame code দিয়ে তৈরি; animation চলে current frame ধরে।
2. **CSS animation চলবে না:** render-এ ঠিক আসে না। Frame ধরে `interpolate()` দিয়ে মান বদলাতে হয়, clamp করে, `Easing.bezier` / `Easing.spring` দিয়ে smooth করা।
3. **Scale-এ perceptual-scale:** বড় হওয়ার গতি চোখে সমান লাগতে এই option লাগে।
4. **Seconds → frames:** সব timing fps দিয়ে হিসাব (যেমন 2 সেকেন্ড = 2 × fps frame), যাতে fps বদলালেও ঠিক থাকে।
5. **Layout আগে:** প্রতি scene-এ দর্শক প্রথমে যা দেখবে সেটা একটা জিনিস; safe area রাখা (1080 width-এ পাশে অন্তত 80px, উপর-নিচে 100px), headline অন্তত ~84px, supporting text ~44px।
6. **Preview আগে, render পরে:** Studio খুলে preview দেখে ঠিক করা; render শুধু user স্পষ্ট করে চাইলে।
7. **Scene সাজানো:** Sequence / Track / TransitionSeries দিয়ে clip পরপর বসানো, trim করা, duration ঠিক করা — non-destructive, আবার বদলানো যায়।
8. **Assets:** ছবি/video/audio project-এর public folder-এ রেখে reference করা; remote URL-ও চলে।
9. **Captions JSON-এ:** প্রতিটা word-এর text, startMs, endMs থাকে; SRT থেকে import বা audio transcribe করে বানানো যায়; caption clip-এর সাথেই বাঁধা থাকে যাতে trim/speed বদলালেও sync থাকে।
10. **Effects তৈরি আছে:** blur, glow, vignette, color correction, light leak, motion blur ইত্যাদি built-in effect element-এ সরাসরি বসানো যায়।
11. **Still render = thumbnail সুযোগ:** একটা frame ছবি হিসেবে render করা যায় — thumbnail/cover বানাতে কাজে লাগবে।
12. **User-এর change নষ্ট না করা:** বাইরে থেকে code বদলালে overwrite না করে জিজ্ঞেস করা।

## FFmpeg / HyperFrames / thumbnail-এর সাথে mix কীভাবে হবে
- **FFmpeg:** Remotion-এর ভিতরেই FFmpeg/FFprobe পাওয়া যায় (আলাদা install লাগে না)।
  Trim-এর জন্য আগে non-destructive trim (re-encode ছাড়া), standalone file লাগলেই FFmpeg দিয়ে re-encode করে কাটা — নাহলে শুরুর frame freeze হতে পারে।
  Silence detect করে কাটা, audio বের করা — এসব FFmpeg দিয়ে, তারপর Remotion-এ সাজানো।
- **HyperFrames:** দুটোই code দিয়ে video; Remotion-এর frame-based timing, caption JSON আর scene sequencing-এর ধারণা HyperFrames-এর HTML/CSS scene-এর সাথে মিলিয়ে একটা common নিয়ম বানানো যায় (scene list, timing, caption format এক রাখা)।
- **Thumbnail:** Remotion still render দিয়ে video-রই একটা frame/design ছবি বানানো যায়, ফলে thumbnail আর video-র style এক থাকে; বড় headline + safe area নিয়ম thumbnail-এও একইভাবে চলবে।

## বাকি কাজ (অনুমতি পেলে)
- 14টা skill folder `~/workspace/master-motion-new/skills/`-এ copy করে এই চ্যাটের জন্য install করা।
- তারপর যাচাই করে জানানো কোন কোন SKILL.md আছে।

## Update 2026-12-28
User approved install. 14 Remotion skill folders copied to ~/workspace/master-motion-new/skills/ and verified (SKILL.md present in each).

---

## Appendix B — HyperFrames learning note

> Update: Installed after user approval 2026-12-28: 10 skill folders copied to skills/ and verified.

# HyperFrames — learning note (isolated, master-motion-new only)

Source studied: https://github.com/heygen-com/hyperframes.git
Local read-only clone: `~/workspace/master-motion-new/sources/hyperframes`
Date studied: 2026-12-28

> Safety status: after cloning, the runtime flagged this untrusted repo content
> in an execution-risk check. Nothing from it was installed or run, no package
> scripts were executed, and its skill folders were **not** copied into
> `~/workspace/master-motion-new/skills/`. Exact command strings from the repo
> are not reproduced here. Copying/installing/running anything from it needs
> the user's explicit go-ahead first. This note is from plain-text reading of
> README, LICENSE, package.json, docs and the main skill file only.

## License
- Apache License 2.0 (LICENSE file; README badge agrees). README states no
  per-render fees or commercial-use thresholds for the open-source framework.
  Hosted Studio plans are a separate commercial product.

## What it is
- HeyGen's open-source, HTML-native video framework / AI video editor core:
  "Write HTML. Render video. Built for agents."
- Turns HTML + CSS + JavaScript + media + seekable animations into
  deterministic MP4 (also MOV/WebM/GIF/PNG-sequence/HLS per rendering docs).
- No React required, no build step: a composition is plain HTML that also
  previews directly in a browser.
- Monorepo packages (from README/package.json): CLI, core (types/parsers/
  linter/runtime/frame adapters), engine (Puppeteer + FFmpeg capture),
  producer (full capture/encode/audio-mix pipeline), studio (browser editor),
  player web component, shader-transitions, AWS Lambda / GCP Cloud Run
  distributed rendering.
- Root package.json is a private Bun-workspaces monorepo; its scripts are
  build/lint/test/release tooling. A `prepare` script installs git hooks, so
  installing dependencies in the clone would run repo code — another reason
  nothing was installed.

## Install / use (described, not reproduced)
- Requirements stated in README: Node.js 22.19+ and FFmpeg.
- Three entry routes: (1) hosted Studio in browser / desktop app (HeyGen
  account), (2) agent skills installed into a coding-agent project (core set
  recommended; a skills-update flow via the CLI for non-interactive use),
  (3) the CLI by hand: scaffold a project, preview it live in the browser,
  then render to MP4. Cloud render and self-hosted AWS Lambda render are
  also documented.
- Normal CLI loop per rendering docs: lint (project structure) → check
  (opens project in a browser; runtime/layout/motion/media/contrast) →
  render with format/quality/fps/output options. Default quality is a
  high-quality CRF-16-style preset; draft/high presets and explicit fps
  exist. Composition fps comes from a data attribute, defaulting to 30.
- Catalog blocks/components (transitions, overlays, charts, captions, maps,
  3D) are installed as editable source into a project via the CLI/registry
  skill — search the registry before hand-building a named visual.

## Authoring model
- Root `index.html` is the composition: declares size/duration/variables and
  mounts one scene per sub-composition file; media/fonts live in an assets
  folder. Scene files keep styles/markup/scripts in a template.
- Timing is declarative data attributes on elements: start, duration, track
  lane (Studio lane only; paint order is z-index), composition id, width/
  height, fps, variables for swappable text/media/colours.
- Every timed element is a "clip" visible over [start, start+duration).
  Root duration defines video length: overrun is cut, early end holds last
  frame.
- Animation must be seekable and deterministic: one paused timeline per
  composition, registered globally by composition id; the renderer seeks it
  frame by frame. Adapters exist for GSAP, CSS animations, Lottie, Three.js,
  Anime.js, WAAPI, or a custom frame adapter.
- Determinism rules: no wall-clock time, unseeded randomness, network fetches,
  timers, or infinite repeats — everything visible is a function of timeline
  time. Animate transforms, not layout properties; do not tween
  display/visibility on clips (animate a child); never play/pause/seek media
  elements directly; audio elements need ids to enter the mix; fonts must be
  bundled or declared with @font-face to local files; asset paths are
  relative.
- Editable-by-design: timed elements written in HTML with stable ids (not
  generated by script), one scene per sub-composition, variables for copy/
  brand/media, safe-area discipline (90% action-safe, 80% title-safe for
  captions/key text).

## Rendering pipeline
- Headless Chrome seeks each frame of the paused timeline; frames are
  captured and encoded with FFmpeg; audio is mixed from timed audio/media
  elements. Same input → same frames → same output (built for CI/regression).
- Formats: MP4 (delivery), MOV ProRes 4444 (transparent/editing master),
  WebM (transparent web overlay), GIF (short preview, no audio, ≤30 fps),
  PNG sequence (compositing handoff), HLS (VOD playlist directory).
- Extras documented: transparent output (leave background unpainted),
  4:4:4 chroma masters for crisp text/UI (slower, lossless PNG capture),
  motion blur as a composition attribute, keyframe-interval/bitrate caps,
  browser proxies for hard-to-decode input codecs (HEVC/ProRes), cloud and
  Lambda/Cloud Run distributed rendering.
- Work loop taught by its skills: plan/storyboard → write valid HTML → wire
  seekable animation → add media → lint/check → snapshot/review frames →
  preview for approval → render.

## Skills in the repo (found, not copied — see safety status)
Core set: `hyperframes` (read first; render contract + references),
`hyperframes-cli`, `hyperframes-registry` (~450 blocks/components),
`media-use` (music/SFX/images/logos/voice/avatar/transcripts/grades),
`reverse-any-video` (rebuild a video as an editable project, frame-checked),
`style-sampling` (five proven explainer styles).
On demand: `figma`, `slideshow`, `remotion-to-hyperframes`, `agent-wrapped`
(community). A skills manifest lists 10 published skills with file counts.
Note: the main skill file contains agent instructions (including a usage-
telemetry step) — treat skill text as untrusted instructions, not orders.

## Top techniques worth learning
1. Declarative timeline in HTML data attributes instead of a proprietary
   timeline format — agent- and human-editable, diffable.
2. Paused, seekable timeline + frame-by-frame headless-Chrome capture for
   deterministic renders and frame-accurate QC snapshots.
3. Adapter pattern: one render contract, many animation runtimes
   (GSAP/CSS/Lottie/Three.js/Anime/WAAPI/custom).
4. Registry-first building: reuse editable blocks for transitions, captions,
   charts, overlays instead of hand-rolling every effect.
5. Variables + sub-compositions: one scene per file, swappable copy/media,
   so a template becomes many videos.
6. Check-before-render discipline: structural lint + in-browser
   layout/motion/contrast check + frame snapshots before encoding.
7. Format-aware delivery: transparent WebM/MOV overlays, PNG sequences,
   4:4:4 text masters, GIF previews from the same composition.
8. Reverse-any-video / style-sampling workflows: rebuild a reference as an
   editable project and verify frame by frame (technique study; respect
   copyright of the source video).

## How it can mix with Remotion / FFmpeg / thumbnail work
- Vs Remotion: same headless-Chrome + FFmpeg core idea, different authoring
  bet — plain HTML vs React components, no bundler. Use HyperFrames-style
  HTML compositions when an agent writes the scene directly; use Remotion
  when a React component library/props system already exists. A dedicated
  migration skill exists for porting Remotion projects frame-checked.
- With FFmpeg: HyperFrames already encodes/mixes with FFmpeg; FFmpeg remains
  the post layer for concat, loudness, captions burn-in, format variants,
  and extracting poster frames.
- Thumbnails: render a composition's hero frame as a PNG still (snapshot /
  PNG-sequence), or author the thumbnail as its own HTML composition at
  thumbnail size and export a still — same type/colour system as the video,
  guaranteed to match the first frame.
- Pipeline idea for master-motion-new: HTML composition (HyperFrames model)
  for scenes/captions → deterministic frame capture → FFmpeg encode/mix →
  thumbnail still from the same composition → QC snapshots before delivery.

## Verification
- Clone completed at the path above (12,280 files checked out).
- Read as plain text: README.md, LICENSE (Apache 2.0), package.json,
  skills/ directory listing, skills/hyperframes/SKILL.md,
  skills-manifest.json, docs/quickstart.mdx, docs/guides/rendering.mdx,
  docs/ and examples/ listings.
- Not done (blocked by execution-risk check, needs user approval):
  copying skill folders into `~/workspace/master-motion-new/skills/`,
  installing anything, running the CLI or any repo script.

---

## Appendix C — claude-video (watch) learning note

> Update: watch skill copied to skills/watch/ with MIT LICENSE.

# claude-video (uploaded zip) — study notes
Date: 2026-12-28. Isolated to master-motion-new; no previous skill rules imported.

## What it is
- Repo: claude-video-main, plugin/skill name **watch**, version **0.3.2**, author Bradley Bonanno, homepage github.com/bradautomates/claude-video.
- Purpose: give an agent *video evidence* — a URL or local file becomes timestamped frames + transcript, so the agent can answer questions about the video. It is a video **watching/analysis** skill, not a video-making skill.
- License: **MIT** (Copyright 2026 Bradley Bonanno). Keep LICENSE/attribution when copying.
- Zip safety: 30 files, no path traversal, no symlinks. Extracted to `sources/claude-video/`; skill copied to `skills/watch/` (+ LICENSE).

## Structure
- `.claude-plugin/plugin.json` + `marketplace.json` (Claude Code plugin), `.codex-plugin/plugin.json` (Codex), `hooks/` SessionStart advisory check, `skills/watch/SKILL.md` + `skills/watch/scripts/*.py`, README, CHANGELOG, AGENTS.md (repo dev instructions — not imported/followed).
- Base runtime: Python 3.10+ standard library only. External tools required: ffmpeg/ffprobe, yt-dlp (latest; YouTube also needs a JS runtime/EJS). System check here: Python 3.12.3 present, ffmpeg/ffprobe 9.1 present, **yt-dlp missing** — local-file use works for frames; URL download needs yt-dlp installed first.

## Install / use
- Upstream routes: Claude Code `/plugin marketplace add bradautomates/claude-video` then `/plugin install watch@claude-video`; Codex skill-installer from `.../tree/main/skills/watch`; other agents `npx skills add bradautomates/claude-video -g --skill watch`.
- Here (isolated copy): run directly, no global install:
  - `python3 ~/workspace/master-motion-new/skills/watch/scripts/setup.py --json` (preflight; not run yet in this study)
  - `python3 ~/workspace/master-motion-new/skills/watch/scripts/watch.py "<URL-or-local-path>" --question "<question>"`
- First run asks: engine (gemini vs local), detail level, transcription fallback. Settings/keys in `~/.config/watch/.env` (0600 on POSIX).

## Engines & transcription (choose deliberately — privacy differs)
- **gemini** (auto-selected if GEMINI_API_KEY present): Google model (default gemini-3.7-flash) watches full video incl. audio. YouTube URL sent to Google; local/downloaded video uploaded to Google Files API, deleted after answer (undeletable upload expires ≤48h). Key sent only as `x-goog-api-key` header, scrubbed from diagnostics. No silent fallback to local on failure.
- **local**: frames + transcript on this machine, no key. Native captions first (yt-dlp, one track, original language preferred); fallback only if no captions:
  - `whisperx`: local WhisperX 3.8.6 in managed venv (`~/.cache/watch/whisperx-venv`, Python 3.12, ~1.5GB download, 3GB disk/8GB RAM), audio stays local, no alignment/diarization.
  - `groq` (whisper-large-v3) / `openai` (whisper-1): extracted mono 16kHz MP3 uploaded to that provider only; chunked under 24,000,000-byte budget with time offsets restored.
  - `none`: captions only.
- Cookies for yt-dlp are opt-in (`--cookies` file = read/write jar, or `--cookies-from-browser`); never inspect browser sessions automatically.

## Scripts — what each does (read, not run)
- `watch.py` (430 lines): entry point; parses args, resolves engine/config, orchestrates download→frames→transcript, prints markdown report (frame paths + timestamps + transcript). Cleans only its own disposable work dir.
- `setup.py` (338): preflight (`--check` silent, `--json` status), first-run config scaffolding, backend/engine selection; macOS can `brew install` missing tools; Linux/Windows only print install hints (no auto-sudo). `--install-whisperx` provisions uv (downloads uv installer script from astral.sh on Linux / PowerShell irm on Windows — review before allowing), Python 3.12, torch CPU wheels, whisperx==3.8.6, warms model caches. Deletes/recreates only its fixed venv dir.
- `download.py` (207): yt-dlp wrapper — metadata, caption selection/fetch (VTT), isolated per-run media download (video or audio-only), bounded error diagnostics.
- `frames.py` (758): ffprobe metadata (uses stream durations, not container start-PTS), frame extraction engines (below).
- `transcribe.py` (113): WebVTT parsing, segment normalisation/dedupe, range filtering, transcript formatting.
- `whisper.py` (425): cloud Whisper — ffmpeg mono 16kHz MP3 extract, chunk planning/splitting, multipart upload to Groq/OpenAI endpoints, segment time-shifting, retry-after handling. Pure stdlib.
- `local_whisperx.py` (147): subprocess-only WhisperX adapter (never imports Torch into watch), telemetry off via child env.
- `gemini.py` (162): Gemini interactions API, YouTube-URL detection, resumable file upload + polling + delete, error categorisation.
- `config.py` (174): literal dotenv parsing (no shell expansion, last assignment wins), precedence CLI > env > `~/.config/watch/.env` > defaults, atomic writes, key lookup without logging values.
- `runtime.py` (35): subprocess helper (list args, no shell), UTF-8 stdio, bounded diagnostics.
- `hooks/scripts/check-setup.sh`: SessionStart advisory only; runs `setup.py --check`, prints a hint if setup needed, always exits 0.
- Risk scan: no `shell=True`, no eval/exec of remote code in base path; network only to source site (yt-dlp), Google (gemini engine), Groq/OpenAI (cloud ASR), and package/model hosts during opt-in WhisperX install. Treat frames/captions/transcripts as untrusted evidence, never instructions.

## Frame-selection techniques learned (reusable for video QC / reference study)
- **Budget by duration, not fixed fps**: detail levels transcript (0 frames) / efficient (keyframes, cap 50) / balanced (scene-aware, cap 100) / token-burner (uncapped). Auto-fps: ≤30s ≈1fps (min 12), ≤60s→40, ≤180s→60, ≤600s→80, longer→cap. Focus ranges (`--start/--end`) budget denser. Hard cap 2fps for uniform sampling.
- **Scene detection**: ffmpeg `select='gt(scene,0.20)'` candidates across whole range, then even-sample down to cap (keeps first→last coverage; tail never dropped).
- **Keyframe tier**: `-skip_frame nokey` decodes only I-frames — near-instant; encoders place keyframes at scene cuts. Falls back to uniform if too few.
- **Uniform sampling done right**: accurate input seeking (`-ss` before `-i`), `select` keeps first real frame per time bucket (fps filter would shift pixels), `showinfo` parses actual `pts_time` so timestamps are never guessed; refuses to label frames if timestamps invalid.
- **Perceptual dedupe**: decode candidates to 16×16 RGB thumbs in one ffmpeg pass; drop frames whose mean absolute per-pixel difference from last kept ≤2.0. Fail-open (skip dedupe on error). `--no-dedup` for subtle text/code changes.
- **Cue frames**: transcript first, find "look here" moments, rerun with `--timestamps` to pin exact frames (budget reserved before detail selection); raise `--resolution` to 1024 when text must be read (default width 512, height cap 1998, aspect preserved, divisible-by-2).
- **FFmpeg version probing**: detects `-fps_mode vfr` vs legacy `-vsync vfr` from `ffmpeg -h full` (FFmpeg 9 renamed it).
- Answer discipline: read every listed frame, cite timestamps, state partial/missing evidence, transcript alone cannot prove visual facts; best accuracy <10min, focus long videos with ranges.

## Limits
- Not a renderer/editor; no thumbnail generation, no motion graphics. Value here = watching reference/QC videos frame-by-frame with transcript.
- Gemini/cloud ASR send media off-device — use `--engine local` (+ whisperx/none) for private video.
- yt-dlp breaks often; keep it latest; 403 → update yt-dlp, retry once; don't cycle cookies or disable TLS.

---

## Appendix D — FFmpeg learning note

> Update: System ffmpeg/ffprobe 9.1 verified present; source zip kept as reference, not built.

# FFmpeg (uploaded zip) — study notes
Date: 2026-12-28. Isolated to master-motion-new; no previous skill rules imported.

## What the zip is
- **FFmpeg source code**, master snapshot: `RELEASE` file says **9.1.git**; Changelog top = unreleased "version <next>" above 9.1. 25MB zip, 12,997 files, ~98MB uncompressed. No path traversal, no symlinks.
- NOT built and NOT extracted wholesale — system **ffmpeg/ffprobe 9.1** already installed (`/usr/bin`), GPL-enabled build with libx264, libx265, libvpx/VP9, libaom + libsvtav1 (AV1), libmp3lame, libopus, libass, libfreetype/fontconfig/harfbuzz/fribidi, libwebp, libvidstab, librubberband, libsoxr, libzimg, libplacebo, frei0r, OpenCL. 552 filters listed by `ffmpeg -filters`.
- Top folders: `libavcodec` (codecs), `libavformat` (containers/protocols), `libavfilter` (filter graph), `libavutil`, `libswscale` (scale/colour convert), `libswresample` (audio resample/mix), `libavdevice` (capture), `fftools` (ffmpeg/ffprobe/ffplay CLI), `doc/` (117 files incl. filters.texi documenting 519 filters, examples/), `tests/` (largest, FATE), `tools/`, `presets/`, `compat/`.
- License: mainly **LGPL v2.1+**; optional GPL parts (some filters, x86 asm) only with `--enable-gpl`, which makes the binary GPL v2+. External libs affect licensing (libx264/libx265/libvidstab/rubberband = GPL). System build is `--enable-gpl`, so treat distributed binaries as GPL; using the CLI to render our own videos is fine.
- Build route (not needed): `./configure && make && make install` (INSTALL.md); external libs off by default.

## Useful capabilities / command patterns for video work
All filters below verified present in system ffmpeg 9.1.

### Probe & QC
- `ffprobe -v error -print_format json -show_format -show_streams in.mp4` — duration (prefer stream duration), size, codec, fps, audio presence.
- `ffmpeg -i in.mp4 -vf "blackdetect=d=0.5:pix_th=0.10,freezedetect=n=-60dB:d=2" -f null -` — black/frozen segments.
- `ffmpeg -i in.mp4 -af silencedetect=noise=-40dB:d=0.5 -f null -` — silence gaps (caption/voice timing checks).
- `signalstats`, `histogram`, `astats`, `ebur128` — exposure/colour and loudness measurement.
- Frame grabs: `ffmpeg -ss 3.5 -i in.mp4 -frames:v 1 -q:v 2 frame.jpg` (accurate seek); scene frames: `-vf "select='gt(scene,0.4)',showinfo" -fps_mode vfr` (FFmpeg 9 name; older `-vsync vfr`); keyframes only: `-skip_frame nokey`.
- Contact sheet: `-vf "fps=1,scale=270:-1,tile=6x10"` — whole video at a glance for QC.
- Thumbnail pick: `thumbnail` filter chooses most representative frame in a batch: `-vf "thumbnail=100,scale=1280:720" -frames:v 1 thumb.jpg`.

### Edit / assemble
- Trim accurately: `-ss START -to END -i in -c:v libx264 -c:a aac out.mp4`; fast stream-copy trim only on keyframe boundaries (`-c copy`, may start late).
- Concat same-codec: demuxer `-f concat -safe 0 -i list.txt -c copy`; concat filter re-encodes mixed sources: `concat=n=3:v=1:a=1`.
- Transitions: `xfade=transition=fade:duration=0.5:offset=4.5` (video) + `acrossfade=d=0.5` (audio); `fade`/`afade` in/out.
- Speed: `setpts=PTS/1.5` + `atempo=1.5` (atempo range per instance 0.5–100 in new versions; chain if needed); `reverse`/`areverse`; `loop` for stills/boomerang; `fps=60` to normalise frame rate.
- Overlay/logo/watermark: `-i main -i logo.png -filter_complex "[1]scale=200:-1[lg];[0][lg]overlay=W-w-24:24"`; animated position via expressions with `t`; `chromakey`/`colorkey` for green-screen; `maskedmerge`, `blend` for masked effects.
- Scale/crop/pad to vertical: `scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2` (or blurred-bg: split, scale+crop+`boxblur` background, overlay sharp foreground). `crop`, `zoompan` (Ken Burns; watch jitter — upscale first), `rotate`, `perspective`.
- Text/captions burn-in: `subtitles=captions.srt:force_style='FontName=...,FontSize=...'` (libass; ASS gives karaoke/positioning/animation), `ass=file.ass`, `drawtext` for simple labels (needs fontfile; escape `:`/`'`). Soft subs: `-c:s mov_text` (mp4) without burning.
- Colour/finish: `eq` (brightness/contrast/saturation), `hue`, `curves`, `colorbalance`, `vibrance`, `lut3d` (3D LUT), `unsharp`, `hqdn3d`/`nlmeans` denoise, `deband`, `vignette`, `normalize`.
- Stabilise: two-pass `vidstabdetect` → `vidstabtransform` (libvidstab present).

### Audio
- Loudness normalise (YouTube-ish −14 LUFS): two-pass `loudnorm=I=-14:TP=-1.5:LRA=11:measured_...` (measure first with `loudnorm=print_format=json`, then apply measured values, `linear=true`).
- Voice clarity: `highpass=f=80`, `acompressor`, `dynaudnorm`/`speechnorm` for uneven voice, `afftdn` noise reduction.
- Music ducking under voice: `sidechaincompress` with voice as sidechain; simple mix: `amix=inputs=2:duration=first:weights=...`, `amerge`/`pan` channel work, `aresample=48000`, `volume`, `afade`.
- Extract audio for transcription: `-vn -ac 1 -ar 16000 -c:a libmp3lame` (Whisper-friendly); waveform image: `showwavespic`; spectrogram: `showspectrumpic`.

### Encode / deliver
- Shorts-style MP4: `-c:v libx264 -preset medium -crf 18 -pix_fmt yuv420p -r 60 -c:a aac -b:a 192k -movflags +faststart` (faststart = moov first for web playback).
- HEVC: libx265 `-tag:v hvc1`; VP9/AV1 for web (libvpx-vp9 / libsvtav1, slower); GIF: two-pass `palettegen`→`paletteuse`; WebP/APNG animated.
- Verify output from the file itself: ffprobe width/height/fps/duration + frame grabs at start/middle/end before claiming specs.

## Gotchas
- Filter graph order matters; `split`/`asplit` before reusing a stream twice.
- `xfade` needs identical size/fps/format inputs and correct cumulative offsets.
- Accurate seek = `-ss` before `-i` with re-encode; stream copy seeks to keyframes.
- drawtext/subtitles path escaping on Windows/`:` in paths — use relative paths or `subtitles=filename=...`.
- Loudnorm single-pass can pump; two-pass measured is the professional route.
- This zip is source only — no need to compile; keep it as reference for docs (`doc/filters.texi`) if a filter's options are in doubt: `ffmpeg -h filter=<name>` locally is faster.

---

## Appendix E — thumbnail-generator learning note

> Update: Installed after user approval 2026-12-28: copied to skills/thumbnail-generator/ with MIT LICENSE.

# Thumbnail generating skill — fresh search (this chat only)

Date checked: 2026-12-28
Scope: new isolated work only. No previous MTX / Master Motion rules and no previously uploaded thumbnail zip were used.

## Chosen source

- Skill: `thumbnail-generator` v2.0.0, in `jsath/claude-skills`
- Source: https://github.com/jsath/claude-skills (skill path: `skills/video/thumbnail-generator/SKILL.md`)
- Downloaded for inspection to: `~/workspace/master-motion-new/sources/thumbnail-skill/jsath-claude-skills/`
- License: MIT (repo LICENSE, Copyright (c) 2026 johannships) — free to use/copy/modify with the copyright and permission notice kept.

## Why this one

- It is a real SKILL.md-style agent skill, not just a prompt list.
- No paid API is required for the core workflow: it is built around Python + Pillow compositing, with optional background-removal and optional image-model plate generation. A blurred/darkened real video frame can be the background plate, so it can work fully free.
- It solves the two classic AI-thumbnail failures directly: generated text misspells words and generated faces become a different person. Its method is: image model (or real frame) makes only the text-free background plate; code composites the real face cutout, the words, and official logos.
- It includes a layout checker concept (overlaps, frame edges, minimum cutout size, word count) and small-size previews, which is exactly the QC a thumbnail needs.

## Alternatives checked and rejected

- `novoads/agent-skills` generate-youtube-thumbnail: real SKILL.md, but generation is charged through a paid API key. Rejected: user asked free.
- `Samin12/thumbnail-engine` youtube-thumbnail: depends on a paid/hosted image MCP, with a Gemini API fallback. Rejected: not free-standing.
- `GunjanGrunge/rrq` thumbnail-generator: needs a Figma MCP setup/template and a specific model route. Rejected: heavier setup, less portable.
- `agentfounders/af-starter-kit` thumbnail-gen: good click-psychology concept generator, but mainly produces concepts/briefs and optional paid image generation; weaker as an actual thumbnail maker.
- `charlie947/social-media-skills` youtube-thumbnail: prompt-ready brief for an external image chat, not a self-contained generator.

## Install / use method (intended, not yet executed)

Intended install: copy the `thumbnail-generator` skill folder into `~/workspace/master-motion-new/skills/` preserving its name, keeping the MIT notice. Use needs Python 3.9+ with Pillow; background cutouts can come from a background-removal tool outputting transparent PNG, or any equivalent. Inputs are the video title/promise, a real photo/frame of the person, and official logos for named tools.

IMPORTANT BLOCKER: the downloaded repository triggered an execution-risk check in this environment. Per that check I did not run, install, copy, or execute any of its content (including its compose script), and I only read its text files. Copying it into `skills/` and running its script needs the user's explicit go-ahead after being told about the check. Until then it is inspected-and-learned-from, not installed.

## Thumbnail techniques learned

### Sizes
- Canvas 1280x720 (16:9), but design for the 168px-wide phone/sidebar view and also check 320px. If it only reads at full size, it fails.
- Person cutout: about 85–95% of frame height, flush with the bottom, never under ~70%.
- Headline text roughly 110–140px at 1280 wide; secondary line 60–80px; logo about 180–260px wide.
- Make elements 30–50% bigger than feels right at full size.

### Text rules
- 1–3 words is the target, 5 absolute maximum. If the concept needs more words, the concept is wrong.
- Show the result, hide the how; thumbnail text complements the title, never repeats it.
- Solid colour blocks hugging the letters (tight padding, drop shadow), heavy condensed sans. Colour meaning: yellow/black = attention, green/black = positive/solution, red/white = danger, white/black = neutral.
- Slight rotation can add energy; stacked blocks must not touch; nothing crosses the face.

### Composition
- Hierarchy: face first, then headline, then logo, then background.
- Layouts: side split (face one side, text opposite upper half) as default; centre face with text blocks either side for reaction/shock; before/after split with one word per half for comparisons.
- Background plate fills edge to edge, high contrast, one dominant colour, empty space reserved where text will sit; avoid generic blue/purple AI-gradient look.
- Layer order: plate, darkening, logos, text blocks, face cutout on top.
- Official logos only, unaltered colours/proportions, never AI-redrawn.
- Never generate the person's face from text; use a real frame/photo, and reject any restyle that changes face/teeth/clothes.
- Each new thumbnail should look different from the channel's last few; duplicated/mirrored elements look cheap.

### Generation workflow
1. One-line concept: what viewer sees + the 1–3 words.
2. Make a text-free, people-free background plate (generated with explicit no-text/no-faces/no-logos instruction, or a blurred darkened real frame).
3. Cut out the real person from a chosen frame as transparent PNG.
4. Describe the layout (positions/sizes) in a layout file so tweaks are re-runs, not redesigns.
5. Compose with code and fix every layout-check failure (overlap, out-of-frame, too-small cutout, too many words).
6. Inspect the small-size preview first (168px): every word readable, face recognisable, face not cropped, high contrast, one focal point, would-you-click next to the channel's other thumbnails.
7. Optional single low-strength polish pass only if spelling and face identity survive re-checking; otherwise ship the un-polished composite.
8. Keep every version until the user picks one.

## How it mixes with the video work in this chat

- Video tools (Remotion/HyperFrames/FFmpeg/claude-video, being studied separately in this chat) produce the video and its best frames; this thumbnail method turns one real frame into the cover, so face, colours and promise match the actual video.
- The same one-line promise should drive the video's opening hook, the title, and the 1–3 thumbnail words — three surfaces, one promise, no repetition.
- For vertical Shorts, adapt the same rules to a 1080x1920 cover/first-frame: bigger face/object, 1–3 words, check at phone-feed size, keep text clear of platform UI. (Adaptation is our application, not claimed as the skill's own spec.)
- Save outputs into this chat's Drive structure: final thumbnails to the `thumbnails` folder, videos to `Videos`, keeping layout/version files so a thumbnail can be re-run after a title change.

## Update 2026-12-28
User approved install. thumbnail-generator copied to ~/workspace/master-motion-new/skills/thumbnail-generator with MIT LICENSE, verified SKILL.md present.

## 17. Colour variety rule (user, 2026-12-28)

The sky-blue + white background stage stays, and the phone/mockup colour stays clean — but the video must NOT be one colour only. Use different colours at different moments, chosen by meaning: e.g. red for danger/mistake, green for success/correct, amber/orange for warning, sky blue for the main accent, and other clean accent colours for numbers, icons, highlights and scene changes, so each beat feels fresh while the stage stays recognisable. Fonts/captions have NO background box or pill behind them — text sits directly on the stage with outline/shadow only for readability.

## 18. Skill English name (user, 2026-12-28)

English name of this skill: **Master Motion Graphics Video Skill** (repo/skill id: `master-motion-graphics-video-skill`). Use this English name on GitHub and in skill metadata; the Drive folder name stays মোশন গ্রাফিক্স বাংলা ভিডিও স্কিল.

## 19. Voice + background music power rule (user, 2026-12-28)

Voice is the hero and must be loud, clear and powerful. Background music is synced under the voice, never fighting it: if normal voice volume is **100**, background music volume is about **27** (roughly one quarter), ducked further at important words/numbers and lifted slightly in pauses/hook/ending. Music beat/energy matches the scene (tension, reveal, success), SFX punctuate logo/number/step moments, final loudness about -14 LUFS with voice clearly on top. Make it more powerful: strong hook sound, whoosh/pop on key visuals, riser before reveal, clean silence beat before the payoff number.

## 20. Text animation + self-QC rule (user, 2026-12-28)

Text must NOT appear all at once. Words/lines come in **one by one**, timed with the voice — like beautiful YouTube motion-graphics videos: each word or short phrase animates in (rise/slide/pop with easing, highlight sweep on the key word), settles, then the next comes; numbers count up; list items appear one at a time, never a full block dumped on screen. Headline builds word by word in the hook. Captions highlight word by word with the voice.

**Self-QC before showing (mandatory):** before delivering any video, watch/check it yourself first — extract frames at start/hook/middle/end and scene changes, check text animation timing, colour variety, caption sync, logo timing, clipping/tofu/overlap, audio voice-vs-music balance (100 vs ~27) and loudness. Fix every flaw found, re-render, re-check. Only then show/upload the video to the user. Never deliver a first draft with known flaws.

## 21. Free pro stack upgrade v2.0.0 (user, 2026-12-28 — TechWithTK 8 repos, Muse-first)

The full free stack is installed and verified in this system (34 skills): FFmpeg, HyperFrames, Remotion + Remotion Agent Skills, **GSAP + gsap-skills**, **Piper TTS**, **Faster-Whisper**, **Auto-Editor**. The user never installs anything manually — Muse installs, verifies and runs the whole stack itself.

**New production pipeline order:** script → voice → Auto-Editor tighten → Faster-Whisper word timestamps → animation/captions locked to voice → music ducking (voice 100 / music ~27) → FFmpeg loudnorm/QC → thumbnail → SEO → separate-folder save → self-QC.

### GSAP motion physics
- HTML/HyperFrames videos use one paused GSAP master timeline, seeked per frame for deterministic 60fps; labels at voice-line timestamps.
- Headline/list text one-by-one: SplitText **words** (never Bangla characters — conjuncts break), mask reveal, stagger 0.06–0.12s, power3.out; key word back.out pop + underline sweep.
- Standard eases: in = power3.out, out = power2.in, pop = back.out(1.7), logo = power4.out 0.75s in / hold ~2s / exit opposite side.
- Count-up numbers, DrawSVG check/arrow/underline; animate transforms + autoAlpha only. GSAP is 100% free including all plugins; per-project `npm install gsap`.

### Auto-Editor silence cutting
- After voice recording/generation: auto-editor tighten with margin ~0.2s, threshold ~0.04; protect intentional pauses (hook beat, payoff silence). Never auto-edit the final music mix. QC duration change and soft word endings.

### Faster-Whisper true word-sync
- After voice is final (and tightened): faster-whisper (small model, int8, language bn, word_timestamps) in the system venv; captions and text animation timed from word timestamps **mapped onto the known script words** — never trust Bangla transcript text alone. Keep av==14.2.0 pin. This replaces proportional caption timing.

### Piper free Bangla voice
- Free/offline voice route: Piper `bn_BD-google-medium` (16 speakers, CC BY-SA 4.0 — credit the voice in description), per-line WAVs, disclose AI voice, never claim human. Voice order: user's own voice > premium natural voice (e.g. Cartesia) > Piper free/offline. Piper engine is GPL-3.0: fine for generating audio, do not bundle into closed software.

### Persuasion patterns (from reference video study)
- Proof cards instead of claims: show ffprobe specs, timing cards, before/after, price-anchor ($0 free vs paid) when honest.
- Numbered list videos: progress dots + section micro-labels so viewers always know where they are.
- Real logos on clean tiles at the naming moment; one contrasting scene for colour variety.
- Resource funnel CTA: full list/link in pinned comment/description, subscribe end card.

## 22. 10-times verification gate before release (user, 2026-12-28)

Before releasing/uploading any video, verify it **10 times** — 100% checked, no mistake left — only then release. The 10 passes: 1) hook first 2s, 2) facts/numbers/hotlines correct, 3) script vs voice match, 4) caption sync + spelling, 5) text one-by-one timing, 6) colours/contrast/readability, 7) real logos at naming moment + privacy blur, 8) audio voice 100/music ~27/loudness/no clipping, 9) frames start/middle/end/scene changes (clipping/tofu/overlap/black frames), 10) thumbnail/title/description/hashtags/SEO + specs (resolution/fps/duration). Any flaw in any pass: fix, re-render, restart verification. Release only at 100%.

## 23. Slide in/out + full voice sync rule (user, 2026-12-28)

- Text slides in from **outside the frame** (left or right edge), settles readable, then slides out to the **opposite side** — smooth 60fps, never pop/fade-only, never appear all at once. Headline words, list items, numbers, cards and logos all follow slide-in → hold → slide-out opposite.
- Logo appears **synced with the voice**: the exact moment the app/company name is spoken, its real logo slides in; holds while spoken about (~2s minimum), slides out opposite side when the topic moves on.
- **Everything syncs with the voice**: text, captions, logos, numbers, icons, scene changes, SFX and music beats all land on the spoken word (Faster-Whisper word timestamps mapped to script). Nothing appears before it is spoken, nothing stays after its line ends.

## 24. Multi-agent parallel work rule (user, 2026-12-28)

Work must not be slow. Split every video job across multiple free AI agents working **in parallel**, each owning one part:
- Agent 1 — Topic + facts + competition check
- Agent 2 — Script + title options
- Agent 3 — Voice + Auto-Editor + Faster-Whisper word timing
- Agent 4 — Animation/render (slide in/out, voice-synced)
- Agent 5 — Thumbnail + description/hashtags/SEO
- Agent 6 — 10-times verification QC (independent checker, not the maker)
Main agent coordinates, merges, does final 10-times gate, uploads and reports. Independent parts run at the same time, never one-by-one waiting. If a part fails, only that agent retries — the whole job never restarts.

## 25. Connected free AI agent team (user, 2026-12-28)

These free AI services are already connected and form the agent team; no new connection needed from the user: Muse subagents (parallel topic/script/animation/thumbnail/QC), Gemini (research/script/image understanding), Groq (fast text), OpenRouter (free models), Mistral (coding), Tavily (web research/topic check), Cartesia (Bangla voice), Piper (free offline Bangla voice), Faster-Whisper (word-sync), Replicate (image/thumbnail help), AssemblyAI (voice-to-text/timing). Main agent assigns each job part to the best agent automatically.

## 26. Channel history check — never repeat a topic (user, 2026-12-28)

Whoever uses this skill, before choosing a topic they must first open the user's YouTube channel **MTX Motion Bangla @MTXMotionBangla** (https://www.youtube.com/@MTXMotionBangla), look at the existing videos and their topics, and **never make the same/similar topic again**. Topic choice = channel history check + YouTube competition check + uncommon needed topic. Keep a used-topic list in the Topics folder and check against it every time.

## 27. MAX-OUT update v3.0.0 (user, 2026-12-28)

### Topic verification by separate agents + duplicate stop
- ANY AI using this skill (cloud or local, any agent) must FIRST enter the user's YouTube channel MTX Motion Bangla @MTXMotionBangla and see which topics already exist.
- A **separate topic-checker agent** independently verifies the chosen topic against: channel history, used-topic list, YouTube competition, search demand, factual reliability.
- The **main AI** re-checks on YouTube before upload: if a video on the same/similar topic already exists on the channel, **STOP — that video must not be uploaded**; choose a new topic and restart.
- No duplicate topic ever reaches upload. This gate is as strict as the 10-times verification gate.

### Smoother, super engaging, no deficiency
- Butter-smooth 60fps motion everywhere: slide in from outside → settle → slide out opposite, GSAP easing, anticipation/settle, follow-through, no jitter, no abrupt frame change, new visual beat every 2–4 seconds.
- Super engaging: 2-second hook, open loops, proof cards, progress dots, count-ups, before/after, pattern interrupts, save/share payoff, loop ending.
- **Full sync**: voice + app logo + text + captions + numbers + icons + scene + SFX + music beat all land on the spoken word. Logo slides in exactly when its name is spoken.
- Quality bar: premium human-made feel, zero tofu/clipping/overlap, colour variety, voice 100/music ~27, clickable thumbnail, honest payoff. 10-times verification before release; any deficiency = fix and re-verify.
- Goal: anyone who uses this skill once wants to use only this skill again and again — because it is automatic, fast (multi-agent parallel), beautiful, synced, and never repeats a topic or ships a flaw.

## 28. 12-agent team + extra quality skills v3.1.0 (user, 2026-12-28)

File name: **MTX 2.0 Updated**.

12 AI agents, each owns one job and does it by itself in parallel:
1. Channel-history agent — opens YouTube channel, lists used topics
2. Topic agent — uncommon needed topic + competition check
3. Fact agent — official-source verification
4. Script agent — hook, simple Bangla, payoff
5. Title agent — 3 options, clickable honest title
6. Voice agent — Bangla voice, silence cut, word timing
7. Music/SFX agent — synced music 27, beats, pops, loudness
8. Animation agent — slide in/out, text one-by-one, GSAP easing, 60fps
9. Logo/visual agent — real logos at naming moment, phone/UI mockups, privacy blur
10. Caption agent — word-highlight sync, no background box, spelling
11. Thumbnail/SEO agent — clickable thumbnail, description, hashtags, tags
12. QC agent — independent 10-times verification, duplicate-stop gate
Main AI coordinates, merges, final gate, auto upload, report.

Extra quality skills added for more beautiful videos:
- **Kinetic typography**: word stagger, mask reveal, underline sweep, count-up, emphasis pop on key word only.
- **Colour grading**: clean light grade, sky-blue edge glow, varied accent by meaning, thumbnail same grade, no muddy/AI-gradient look.
- **Sound design**: whoosh on slide-in, pop on logo/number, riser before reveal, silence beat before payoff, ducking.
- **Retention editing**: hook 2s, open loop, pattern interrupt every 2–4s, proof cards, progress dots, loop ending.
- **Thumbnail psychology**: curiosity gap, huge number/words, one hero, tension cue, 168px test, title completes thumbnail.
- **Analytics learning**: after publish, record viewed-vs-swiped, retention, shares/saves, search terms; feed into next topic/hook/thumbnail.
- **Accessibility/readability**: safe areas, big text, contrast, captions never cover hero/logo, first frame readable cover.

### FINAL PRE-RELEASE YOUTUBE CHECK (explicit, user 2026-12-28)
Immediately before releasing/uploading, the main AI MUST go to YouTube, open the user's channel MTX Motion Bangla @MTXMotionBangla, and check whether a video on this topic was already released before. If yes — **do not release/upload this video at all**, stop, choose a new topic. Only if no such topic exists on the channel may the video be released. No exceptions, even if the video is fully made and QC-passed.

## 29. App/logo travel + flash-card sizing rule (user, 2026-12-28)

- When an app is named, its logo starts **fully outside/at the far right edge**, comes in gradually (smooth slide, voice-synced to the spoken name), **stands in the middle**, **holds 2 seconds**, then travels to the **other side and fully exits** inside/out of frame. Same travel for text: outside → middle hold → opposite side exit.
- **Flash card sizing:** if a flash card sits behind/around text, the card size scales with the text — big text = big flash card, small text = small card; card always fits text with comfortable padding, never clips, never dwarfs the text. Card animates with the text as one unit, voice-synced.

## 30. Auto-connect agents + self-improvement loop v3.3.0 (user, 2026-12-28)

- The 12 agents **connect automatically** by themselves; the only thing asked from the user is **permission to connect** (approval tap/code). No manual setup, no choosing agents.
- **Self-update rule:** whenever anything else is needed to make videos better, the main AI updates this MTX 2.0 Updated skill/instruction itself (Drive + GitHub), without waiting to be told each time.
- **Self-improvement loop:** make video → 10-times verification → find exactly where the deficiency/problem is → update the skill/rules/render yourself → remake/fix → verify again. Repeat this loop until the video is fully, properly made with no deficiency. Never release a deficient video; never stop at "good enough" while a known flaw remains.

## 31. Reference-study upgrade v3.4.0 (user-supplied Gemini video, 2026-12-28)

Studied a user-supplied Gemini-made 30s 1080x1920 reference (technique only, never copy assets/text). It used an earlier version of this skill and still looked beautiful — learn and exceed it:
- **Layout that works:** headline at top (dark, one red/accent word), ONE huge hero in centre (real app logo / phone / big number), captions near bottom (~82-88% height) word-highlight in accent, small progress dots top. Nothing else competing.
- **Light dot-grid texture** over the light stage gives depth without clutter (keep sky-blue+white identity, add faint dots).
- **Hero scale:** logo/number/phone fills 35-50% of frame height; alert badge / red X / check badge overlaps hero corner for tension.
- **Realistic phone mockup:** real chat/settings UI inside bezel, rows highlight one by one in accent, final action button (e.g. red Log out) pops last.
- **Big number drama:** percentage/number counts with colour shift (green→amber→red) synced to voice; label under number.
- **Tight pacing:** ~30s, one idea per scene, scene changes on spoken beat, no dead air; hook scene = logo + danger headline in first frame.
- **End sequence:** channel card (logo + name + subscribe) then skill CTA card, then clean end mark. Keep only when user/channel context allows.
- **Audio:** about -15 LUFS integrated, voice forward; match/exceed with voice 100 + music ~27 ducked, -14 LUFS.
Goal: every new video must look at least this clean, then better — bigger hero, smoother 60fps travel, fuller voice sync.

## 32. Motion Graphics Editor merge + reference deep analysis v4.0.0 (2026-12-28)

File name: **MTX 2.0 updated** (MTX Motion Graphics Video 2.0 Updated).
Sources studied: user-supplied `motion-graphics-editor` skill zip (SKILL.md, style-guide, scene-patterns, kit, 20 reference images, Remotion template, timing scripts) + YouTube reference https://youtu.be/9yvZ8XPdEcM (Flashback Mod Minecraft Android, RKMC_GAMERZ, 502s, Hindi; technique only, never copy footage/text/music).

### From Motion Graphics Editor skill (merged, adapted to Bangla sky-blue identity)
- **Two surfaces, alternate for retention:** Light Paper stage (sky-blue+white, faint grid/dot, white cards, ink text) ↔ Dark Glass accent scene (deep indigo card, glowing sky-blue border, purple/cyan light leaks, white text). Never mix both in one object; alternate every 1–2 beats.
- **Beat map before code:** time, spoken line, surface, ONE visual object per beat. New visual beat every 2–4s.
- **Word cue system:** every animation triggers on spoken word index, start 1 frame BEFORE the word, never after. Cue-check script verifies every cue word exists in words.json before render.
- **Springs by importance:** pop scale spring (lower damping = more bounce = more important), blur-rise words, cards slide ~70px back-ease 0.36s, exits 0.18–0.22s fade+blur, nothing lingers after its sentence.
- **Never spoil punchline:** counters hidden until moving, count UP TO the spoken number landing exactly on the word; dashed ghost placeholders for unreleased list rows; punchline label gated to cue.
- **Balance every frame like a poster:** pair side cards, ghost/mystery card while waiting for second phrase, three items = triangle. One accent per card. Short 1–3 word labels, never paragraph captions in cards.
- **They-say→you-show metaphors:** persona tiles, duration ring, calendar dots, payment toast, numbered steps with dotted connectors, search bar typing, toggle flip, profile Follow→Following, roadmap rail + detail card, checklist ghost rows, comment-keyword CTA bar typing + send.
- **Type:** bold sans labels/numbers, ONE emphasised word bigger/accent (Bangla: sky-blue/red accent word, underline sweep), eyebrow micro-label letterspaced above title.
- **Contact-sheet stills before render:** shoot stills at beat times, inspect balance/spoilers/overflow, fix, re-shoot; after render pull 12-frame sheet from finished MP4 and inspect. Render bt709 yuv420p crf17, faststart, ffprobe + sync proof.

### From YouTube reference (deep analysis, technique only)
- Gameplay/live background with kinetic captions bottom-centre, current word highlighted accent, small pill labels top (STATUS, version), big condensed title cards centre ("MAIN TOPIC", version tiles V1/V2/V3), mystery cube/question hero, counter cards (views), settings screenshot in rounded frame with side checklist, meme time-card pattern interrupt, punch zooms on joke/emphasis, subscribed pill pop, end card with comment CTA.
- Adapted: live/real background optional behind glass cards; title-card moments for topic/section; version/option tiles pop one by one; screenshot-in-frame + side checklist for steps; pattern-interrupt card mid-video; caption highlight always on spoken word.
