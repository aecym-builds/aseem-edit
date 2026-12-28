---
name: aseem-edit
description: 'Identify the editing pattern a reel needs from the user''s prompt or script, then apply it. Input = the user''s prompt/script; output = the matching genre pattern from the skill''s genre map. Also picks the recreation route for a reel Aseem wants to remake in the exact style: AntiGem alone, AntiGem + CapCut, AntiGem + Alight Motion, or AI images first. Hook first, text is the edit, one grade plus one effect, cut on the beat, localize and end with one prompt. Taught to Doom first from Aseem''s own rules and 70 example reels. Use with the concat skill (the hands) when making or editing a reel.'
license: MIT
---

# aseem-edit

Edit like Aseem. This skill is the brain — the taste, the rules, the patterns.
The `concat` skill is the hands — it drives the Concat editor API. Invoke this
skill together with `concat` whenever you make or edit an Instagram reel.

These rules were taught to Doom first, from Aseem's own words (Dec 6, 2026)
and 70 example reels he sent to learn editing patterns from. They are his
rules, not generic editing advice. Do not soften them, do not add generic
tips, and do not invent effects the tools do not have — report what the
tools cannot do.

## How this skill activates — prompt/script in, pattern out

This skill identifies edit patterns. The input is the user's prompt or
script — that is the source. The output is the matching pattern.

1. Take the user's prompt or script as the source. Read what it is asking
   for: a fan edit, a tutorial, a list, a joke, a slow cinematic piece, a
   localized edit, a statement, a vibe, a single effect, or an explainer.
2. Identify which genre in the map below it calls for.
3. Pick that genre's pattern and apply it — its hook, its text effect, its
   grade, its pacing, its ending.
4. If the prompt/script matches no genre in the map, say so plainly and use
   the closest pattern. Do not invent a new genre on the spot.
5. New reels update the map. When Aseem sends new example reels, classify
   each one into a genre (or add a genre if the evidence demands it) and
   extend the map — the map grows with the examples.

Second mode — recreate a reel: when Aseem sends a reel he wants to remake
in its exact style, answer with the recreation route instead. See
Recreation route below.

## Genre map — each reel is one of its kind

Every example reel is unique, and each one explains its own editing
pattern. The map below is built from all 80 reels Aseem sent (30 on Dec 6 + reel 31 + 18 on the evening of Dec 6, 2026 + 15 on the night of Dec 6 / morning of Dec 7, 2026 + 4 on the evening of Dec 7, 2026 + 2 on Dec 9, 2026 + 7 on the evening of Dec 9, 2026 + 1 on the evening of Dec 9, 2026 + 2 on Dec 10, 2026). When the
skill activates, the genre decides the pattern — not the other way round.

### 1. Lyric-slam fan edit
- **When:** the reel is a fan edit set to a song, and the lyrics drive it.
- **Pattern:** Hook — a giant word slamming in frame 1. Text — lyric slam,
  stacked lyric, or glow text, landing one word at a time on the beat.
  Grade — one strong grade (teal-dark, grey-green, dark blue/purple, red
  monochrome). Pacing — cuts and words on beat drops, speed ramps.
  Ending — the lyric line lands / a poster frame holds.
- **Examples:** reels 3, 5, 13, 16, 20, 25, 30, 37, 38, 47, 48, 49, 51, 52, 55, 74 (37, 38, 47, 48, 49 are kinetic-typography lyric edits from the Dec 6 evening batch; 51 is art + lyrics, 52 animated lyric video, 55 gameplay + lyrics; 74 is a Clayface fan edit — Hindi song + text overlays re-framing a romance lyric as a villain threat).

### 2. Tutorial / how-to
- **When:** the reel teaches something the viewer can copy.
- **Pattern:** Hook — the finished effect first, or a self-test the viewer
  does on their own body. Text — kinetic captions, numbered steps. Grade —
  clean and bright, or the source footage's own look. Pacing — calm
  step-by-step, or jump cuts on every phrase for voiceover-led reels.
  Ending — a comment-keyword CTA ("comment ALIGN").
  New sub-pattern (Dec 6 evening): the AI-tool pitch — a proof-before-pitch
  demo of a skill or prompt set, gated behind a comment keyword ("comment
  CODE / STYLE / EFFECTS for the link"). Verify delivery before trusting
  the pitch: one creator in this batch never sent the skill after commenting.
- **Examples:** reels 1, 2, 4, 31, 32, 33, 34, 35, 36, 39, 44, 50, 56, 62, 63, 64, 66, 67 (31–36, 39 are AI-tool pitches; 44 lists 6 open-source repos for automating video production in code; 50 is an InVideo fisheye pitch, 56 a "taste and style" commentary, 62 a phone-editing series, 63 the Lemo masterclass pitch, 64 a design-archives resource list, 66 a Claude Code film-skill pitch, 67 a paper-collage animation recipe — gated, auto-DM pending).

### 3. Listicle
- **When:** the reel is a numbered list or a same-thing-in-many-styles
  comparison.
- **Pattern:** Hook — the list promise ("10 styles", "3 things"). Text —
  numbered chips ("02/10") and a progress bar. Grade — one consistent look
  across all items. Pacing — one item per beat or section. Ending — a grid
  recap of all items + a comment CTA.
- **Examples:** reel 21 (reel 4 crosses over from tutorial; reel 39 crosses over from tutorial — 7 VFX presets; reel 70 — 12 AI looks on a Windows XP wallpaper, prompts gated behind "comment EFFECTS").

### 4. Meme reframe / punchline
- **When:** the reel is a joke, a skit, or a clip given a second meaning.
- **Pattern:** Hook — the absurd visual or the punchline setup. Text —
  meme caption, torn-paper text, or subtitle punchlines slamming on the
  joke. Grade — the source footage's look, kept consistent. Pacing —
  dialogue-driven; text lands on the punchlines. Ending — the punchline
  lands.
- **Examples:** reels 7, 8, 22, 29, 57, 71 (57 reframes Batman footage with a Hindi voiceover meme; 71 is a 3D animated Halloween skit — one costume = one punchline, 'Be the mogger' reveal).

### 5. Cinematic slow edit
- **When:** the reel is a moody, film-like edit where the grade does the
  emotional work.
- **Pattern:** Hook — a cinematic title card or a striking wide shot. Text —
  minimal: a serif title card or one word at a time. Grade — one strong film
  grade (fire-red, crush-to-black noir, cool teal/grey). Pacing — slow and
  deliberate; the score carries the emotion. Ending — a wide shot holds.
- **Examples:** reels 14, 15, 19, 40, 42, 45, 59, 60, 61, 68 (40, 42 are fan-edit cinematic montages; 45 is a day→night masking transition; 59, 60, 61 are Green Lantern / JoJo / Superman fan-edit montages; 68 is a Baahubali vs Higgsfield A/B trailer test).

### 6. Localization edit
- **When:** the reel takes foreign footage and makes it land for a local
  audience.
- **Pattern:** Hook — localized text or a regional song in frame 1. Text —
  overlays in the audience's language (Telugu/Hinglish), one word at a time.
  Grade — one consistent grade. Pacing — cuts on the regional song's beat.
  Ending — the localized line lands.
- **Examples:** reels 10, 16, 18, 20, 76 (reels 5, 19, 25 cross over from
  lyric-slam / cinematic slow with a regional song as the localization layer; 76 is a Telugu dub + glowing Telugu subtitles on a The Boys scene).

### 7. Text-only statement reel
- **When:** there is no footage — the text is the whole reel.
- **Pattern:** Hook — a provocative statement or a secrecy line in frame 1.
  Text — kinetic typography or giant bold statement text. Grade — one flat
  background (e.g. teal gradient) or one visual motif. Pacing — word by
  word with the voiceover. Ending — a share-bait line.
- **Examples:** reels 6, 27 (reel 47 crosses over from lyric-slam — minimalist black-and-white kinetic typography).

### 8. Vibe reel
- **When:** the reel is a mood, not a message — art plus a track.
- **Pattern:** Hook — the art or subject itself. Text — none. Grade — the
  art's own look. Pacing — one slow Ken Burns pan/zoom for the whole reel.
  Ending — the track ends.
- **Examples:** reels 28, 46, 53, 58, 77, 78 (46 is abstract surreal motion design; 53 is a 2D animated short to a song; 58 is a 3D animated short; 77 is a pixel-art animated Islamic reminder story; 78 is a dancing-at-home vibe reel whose caption highlights key words in yellow).
  Reel 11 is the outlier that proves the rule: no editing at all, 184K likes on star access alone — a vibe reel only works
  when the subject itself is the hook.

### 9. One-effect showcase
- **When:** the reel is one trick, done cleanly.
- **Pattern:** Hook — the effect itself in frame 1. Text — minimal, or
  timed to the song. Grade — the effect's look. Pacing — beat-driven.
  Ending — the effect's payoff frame.
- **Examples:** reels 9 (motion-blur speed ramps), 12 (circular iris
  mask), 17 (clone/echo trail), 26 (pop-art halftone), 50 (fisheye, 3 uses;
  crosses over from tutorial), 65 (live ASCII eye tracking the cursor).

### 10. Explainer / question-led
- **When:** the reel answers a big question with narration.
- **Pattern:** Hook — the unanswered question in frame 1. Text — serif
  all-caps keywords in sync with the narration, plus subtitle pills. Grade —
  one illustrated look (gold-on-black, storybook). Pacing — slow zooms,
  narration-driven. Ending — a comment-bait question + a share-bait line,
  with sources cited on screen.
- **Examples:** reels 23, 24, 72, 73, 75 (reel 24 also uses a numbered 3-birth
  structure — the top reel of the set at 757K likes, 194K shares; 72 is a Telugu 3D metro-construction explainer, 73 a Parshuram/Ravana scripture question, 75 a Telugu 3D sewage-cycle explainer with numbered step labels).

## Rule 1 — Session folders and the purge check

1. On startup, create a dedicated session folder:
   `SESSION_DIR="/sdcard/CapCutAgent/session_$(date +%s)"` and `mkdir -p "$SESSION_DIR"`.
2. During the run, all screencaps, logs, and temp cuts save strictly inside
   `"$SESSION_DIR"`.
3. On finish, export the final video to `/sdcard/Movies/` or `/sdcard/DCIM/`.
4. The purge check: show the export, then ask "Approve edit and wipe temp
   clutter? (y/n)". If yes, wipe with the guard — `rm -rf "${SESSION_DIR:?}"`
   (the `:?` stops an empty variable from ever wiping the wrong folder) — and
   say "Clutter nuked. Kept final video." If no, keep the session artifacts
   at `$SESSION_DIR` for debugging.
5. The same discipline applies to agent runs inside AntiGem (Rule 3): session
   folder, purge check on finish. (Draft rule — Aseem's words were "the cache
   clutter for antigem"; confirm the exact scope with him if it ever matters.)

## Rule 2 — First decision: the hook

It depends on the reel being made, but mostly the hook comes first. Decide
the hook before the song, the clips, or the effects.

## Rule 3 — The text is the edit

In about two-thirds of the example reels, on-screen text carries the content.
Every reel needs a text layer that works with sound off, and the key word
should be the biggest thing on screen.

### Typing / text effect names (seen in the 30 reels)

- **Kinetic typography** — word-by-word pops in sync with voiceover; key words
  in a different colour (e.g. green/purple/red).
- **Lyric slam** — giant condensed words landing one at a time on the beat,
  filling the frame.
- **Word-pop** — a single key word popping big, e.g. green "NOW" in the first
  2 seconds.
- **Glow text** — glowing serif/italic text, sometimes wrapped in perspective
  (CapCut Player 3 effect); glowing lyric text across a face.
- **Stacked lyric** — the same lyric repeated in 3 rows, colours changing per
  row, timed to the song.
- **Subtitle pills** — short subtitles in a black rounded box, Hinglish.
- **Meme caption** — bold torn-paper text reframing a clip + a smaller pill
  sub-caption.
- **Single-word overlay** — one word at a time, synced to dialogue, in the
  audience's language.
- **Perspective text** — text wrapped in perspective onto a surface (CapCut
  Player 3, Rotate 72).
- **Serif title card** — elegant serif title, white with yellow accents; font
  choice sets the mood.

## Rule 4 — Frame 1 holds the payoff or the question

Hooks seen in the reels: the finished effect first, a self-test the viewer
does on their own body, a provocative reframe, a big unanswered question, a
giant word slamming in, or one absurd visual. Never cold-open; put the
payoff, the question, or the weirdest frame in the first 1–2 seconds.

## Rule 5 — One grade + one signature effect, repeated

Each strong reel commits to a single look and a single trick: red
monochrome, crush-to-black noir, fire-red, teal gradient, grey-green,
pop-art halftone — plus one effect done well (clone trail, iris mask,
glowing text, stacked lyric). Pick one grade and one effect and repeat them
through the whole reel; consistency beats variety.

## Rule 6 — Cut on the beat, or slow down to match the track

Lyric words slam on beat drops; slowed/reverb tracks set deliberately slow
pacing; voiceover-led reels use jump cuts on every phrase. Place text and
cuts on the beat, or slow the pacing to match a slowed track — never let
text drift off-beat.

## Rule 7 — Localize, number, end with one prompt

Telugu/Hinglish text and voiceover over English or Hollywood footage,
regional songs under Hollywood footage; numbered structures (3 items,
10 styles, 3 births); and a single conversion mechanic — comment a keyword
for the link, a comment-bait question, a share-bait line. Localize to the
audience's language, structure with numbers, and end with one specific
comment or share prompt. The top reel of the set (the_know_brainer, "Who
was Ravan, really?" — 757K likes, 194K shares) stacks all three.

## How a reel gets made (the workflow)

1. **Story first, genre second.** A flashy edit without a story is just
   noise. Agree the story arc before any effects — e.g. anime power-up:
   calm dark opening, energy building, power-up peak, hero frame holds at
   the end. Then identify the genre the prompt/script calls for and pick
   its pattern from the genre map above.
2. **Hook first** (Rule 2), then the song, then the clips.
3. **Fetch media free**: stock images/video and music from free sources.
4. **Build with the concat skill**: version → create → probe/import →
   edit.apply → save → export.run. 1080x1920 vertical for reels.
5. **Export to Movies/DCIM, purge check** (Rule 1).
6. **Report honestly**: which effects worked and which the tools do not
   have. The API is the honest limit — if an effect does not exist in the
   app's tools, say so; do not fake it.

## Recreation route — remake a reel in its exact style

When Aseem sends a reel he wants to recreate, the skill answers with the
route — which tools, in which order — and the one thing it needs. It does
not guess: the route comes from the per-reel verdicts (68 reels, Dec 8,
2026, in the Feasibility section of reel-lessons.md).

1. Watch the reel, identify its genre and pattern from the map above.
2. Pick the route:
   - **AntiGem alone** — the reel is text, kinetic type, or drawn art.
     Code draws it (HTML/SVG), Concat assembles. Needs: only the
     script/text.
   - **AntiGem + CapCut** — the reel needs real footage plus text, cuts,
     or grade. Needs: the original clip, or a matching free clip.
   - **AntiGem + Alight Motion** — the reel is motion graphics, masking,
     or an effect Concat doesn't have. Needs: the clip, plus the effect
     built in Alight Motion.
   - **AI images first, then AntiGem** — the reel's visuals are generated
     art (10 styles, storybook, PS2 3D, surreal). Needs: AI images (Nano
     Banana / Flow), then code or Concat assembles.
   - **CapCut alone** — the reel is a footage edit with an effect Concat
     doesn't have (clone trail, iris mask). Needs: the clip.
3. Name the one missing ingredient before starting. If the original clip
   is needed and Aseem doesn't have it, say so plainly and offer the
   closest free clip or the code-drawn version instead.
4. Never claim a route works when the verdict is partial (◐) or no (❌).
   Say what's partial and what the fallback is.
5. New recreations feed back: after each remake, note which route was
   used and whether it worked — the verdicts stay honest.

Route evidence: AntiGem fully does 27 of the 68, partly does 38, cannot
do 1 (reel 17, clone trail — CapCut or Alight Motion only); 2 have no
verdict (reels 11, 64 — no editing at all / a resource list, not an edit).
AI video generation only wins where the footage itself is generated
(reels 21, 22, 23, 24, 34, 35, 36, 46, 58, 66, 67, 68).

## How the skill stays current (updation method)

This skill is a living file — it goes stale the moment editing trends move
on. It stays current only by the method below. The agent never invents a
trend: a pattern counts as trending only when it shows up in reels Aseem
sent or in verified trending sources.

1. **New examples in.** Aseem sends new reels (like the 68 that built this
   skill), or Doom watches trending reels in his niche. Every new reel gets
   watched fully, then classified into a genre in the map above.
2. **Map update.** If the reel fits a genre, add its number and note
   anything new — a new effect, text style, grade, or hook. If it fits no
   genre, add a new genre with its pattern. If a genre stops appearing in
   new reels, mark it fading, never delete it.
3. **Trending note.** After each batch of new reels, rewrite the
   "Trending now" note below with the date: which designs are trending
   (the patterns appearing most in the newest reels) and which are fading.
   On activation, when two patterns could fit a prompt/script, the
   trending one wins.
4. **Changelog.** Every update gets one dated line at the end of this
   section: what was added and from which reels.

### Trending now (Dec 28, 2026 — daily discovery, cleared same day on Aseem's Dec 23 delegation)

- New pattern: selective color highlight in captions — white body
  text, yellow on the punchline words ("single era"), over a
  dancing-at-home vibe clip. The highlight IS the edit; the footage
  is only mood. Rule 1 (the text is the edit) holds again — here the
  color, not the size, picks the key words.
- Remembered Dec 9 (daily discovery, Aseem's yes): cinematic
  earphones-and-smile Google Flow trend — reference-video face-swap,
  10 s, 20 Flow credits, character-sheet method; fits genre 5
  (cinematic slow edit), AI video is the route.
  Source: https://www.visulora.in/blog/cinematic-trending-video-instagram-video-prompt
- Remembered Dec 9 (daily discovery, Aseem's yes): AI sweater trend
  — B&W photo, one bright coloured sweater, copy-paste ChatGPT
  prompt; new AI-photo niche, one-colour pop is the whole edit.
  Source: https://www.fastcompany.com/91654571/everyone-on-instagram-seems-to-be-posing-in-the-same-sweater-heres-whats-going-on
- Learned Dec 11 (daily discovery, Aseem's yes): Sheet Lehar /
  Seet Lehar trend — winter 4-beat format set to the Haryanvi song
  "Seet Lehar" (cold wave): asleep under a razai/quilt, quilt flung
  off (the flip IS the transition), shawl/saree pulled on, slow pose
  on a foggy balcony with hot chai. Small "शीत लहर" text top, big
  lyric words popping. Live-action first (@bhavana_.creates, Dec 5);
  AI version is a Google Flow reference-video face-swap (Omni Flash,
  one selfie, face-lock prompt) or two keyframes animated. No CapCut
  template. Fits genre 5 (cinematic slow edit), AI video is the
  route; seasonal winter niche, so Trending now, not a new genre.
  Source: https://www.atlascloud.ai/blog/tips/sheet-lehar-ai-video
- Learned Dec 11 (daily discovery, Aseem's yes): Tujhe Main Pyar
  Karu horror→pink flip — 10 s, exactly 3 shots, hard cuts at 4.13 s
  and 7.43 s. Shot 1 (0–4.13 s): B&W horror — pale grey skin,
  glowing white eyes, messy hair, silent scream. Hard cut. Shot 2
  (4.13–7.43 s): full colour, sunny, soft pink kurta, gentle smile,
  white lens flash at the end. Shot 3 (7.43–10 s): lakeside, turn
  to camera, calm smile, hold still to the end. The contrast is the
  whole edit: scary hook holds the scroll, sweet payoff + song drop
  lands on the first cut. Made in Google Flow: reference video +
  one clear front photo, face/hair lock, 9:16, 1 output, silent
  video, song added after in CapCut/Instagram. Fits genre 4 (meme
  reframe / punchline) with genre 5 grade flip; AI video is the
  route.
  Source: https://promptseen.com/tujhe-main-pyar-karu-viral-editing-prompt/
- Learned Dec 12 (daily discovery, Aseem's yes): Step Into 2027 /
  Burn 2026 — seasonal CapCut template: one photo, torch lights a
  giant "2026", subject walks to camera, glowing "2027" reveal.
  The burn IS the transition; old year destroyed, new year entered.
  Template route (free/credit varies by region), no manual edit.
  Time-boxed: dies after New Year. Trending now, not a genre.
  Source: https://puletech.com/step-into-2027-capcut-template/
- Learned Dec 12 (daily discovery, Aseem's yes): 2026 Moments —
  seasonal year-recap CapCut template: counter ticks 365/365 →
  0/365 over 34 clips, rolling movie-credits ending, 29 s, 16:9.
  The counter is the hook; clips are interchangeable. Listicle
  genre with a countdown spine. Time-boxed to year-end.
  Source: https://puletech.com/2026-moments-capcut-template/
- Learned Dec 13 (daily discovery, Aseem's yes): Snowfall AI trend
  — one photo, 6–8 s: smile to camera, arms-open spin in falling
  snow, point at camera to close. Punjabi clip carries it. The spin
  IS the hook; point is the end prompt. Fits genre 5/8 (cinematic
  vibe), AI video route, winter seasonal.
  Source: https://nextreel.ai/blog/how-to-ride-the-snowfall-ai-trend-with-nextreel
- Learned Dec 13 (daily discovery, Aseem's yes): Cinema Hall Funny
  reaction — photo placed in a red-seat cinema hall (Gemini), then
  8 s Flow reaction: laugh / shock / cry in sequence, caption lands
  in the first second. Caption first, reaction second — text sets
  the joke, face sells it. Fits genre 4 (meme reframe), AI video
  route.
  Source: https://presetseditor.org/viral-cinema-hall-funny-ai-video-prompt/
- Learned Dec 13 (daily discovery, Aseem's yes): Leaving My Old
  Self in 2026 — 15 s seasonal bridge goodbye: old self waves from
  across a misty bridge, embers, no baked text (text added after).
  Separation is the edit: two selves, one crossing. Fits genre 5/7
  (cinematic / text statement), time-boxed to year-end. MakeHit
  credits are paid ($4.99+); prompt is copyable to Flow instead.
  Source: https://makehit.app/leaving-my-old-self-in-2026-ai-trend
- Learned Dec 14: SRK dance-with-star — one photo + prompt, golden
  Bollywood couple dance with the star, 9:16. Celebrity-dance niche;
  the star IS the hook. Genre 5/8, AI video route.
  Source: https://www.timesnownews.com/technology-science/shah-rukh-khan-instagram-trend-follow-this-simple-guide-to-create-viral-dancing-video-with-your-favourite-star-article-156673225
- Learned Dec 14: Game of Thrones 2026 vs 2027 — 15 s, 16:9, teal
  fallen warrior → red sword-draw at 8 s, centre 2026📉/2027📈 text.
  Grade flip carries the year flip. Genre 4/5, seasonal, Flow one photo.
  Source: https://yetechnical.com/game-of-thrones-viral-edit/
- Learned Dec 14: Mass dialogue Alight Motion status — 16:9 photo
  cutout, dialogue audio, bold text zoom/shake on beats, smoke/fire
  overlays, project import. Genre 6 (localization/status), Alight route.
  Source: https://www.uqeditz.com/2026/12/new-trending-mass-dialogue-video.html
- Learned Dec 15: Snow Tunnel Pull-Out POV — 13 s, 9:16, camera
  inside a snow tunnel, a hand pulls the viewer out, continuous walk.
  POV pull-out IS the hook. Genre 5/9, Flow/Gemini one photo.
  Source: https://meraprompt.com/viral-snow-tunnel-pull-out-ai-video-prompt-for-boys-and-girls/
- Learned Dec 15: Airplane Text Animation status — glowing plane +
  neon wave + smooth text animation, Alight Motion XML. Genre 7/9,
  text-animation status niche.
  Source: https://www.youtube.com/watch?v=CYkIffULi1c
- Learned Dec 16: Jatayu reveal — hilltop shadow, Jatayu rises
  behind, wings shield, feathers fall; reveal lands on the sound hit.
  Mythology-reveal niche. Genre 5, ChatGPT keyframes + Flow clips.
  Source: https://pr.aocode.in/prompt/jatayu-ai-video-trend-ramayanas-rises-behind-you/
- Learned Dec 16: TV Se Bahar illusion — 10 s, person pulled out of
  a purple-galaxy TV, hard cut at 4.0 s, silhouette-hole ending.
  Illusion pull-out IS the edit. Genre 9, Flow 2 photos.
  Source: https://promptscenes.in/tv-se-bahar-viral-trend-ai-video-prompt/
- Learned Dec 16: Climb-the-2027-numbers — 8 s climb up giant 2027
  summit digits, arms wide, pull-back. Seasonal; the digits are the
  set. Genre 8, CapCut template route, dies after New Year.
  Source: https://sharjeeltahir.com/blog/goodbye-2026-welcome-2027-ai-video-trend.html
- Learned Dec 17: Invisible Riding — 10 s, 9:16, floating bike pose
  on a village road, dark flash + laugh ending. Genre 9 one-effect
  showcase, Flow one full-body photo, prompt free.
  Source: https://yetechnical.com/invisible-riding-trend/
- Learned Dec 17: Girl Dad AI story — wordless 3D story, pink
  confetti → scrunchie/tea-party beats, 41 s original / 15 s template.
  New wordless-3D-story niche; pattern learned, MakeViral tool is
  paid (228 credits). Genre 5, AI video route.
  Source: https://www.makeviral.ai/templates/pixar-baby-dad-ai-story
- Learned Dec 17: Village Love letter — 15 s, 5 shots, misty lane →
  letter on ledge → read, Hindi-Urdu song. Genre 5/6 cinematic
  localization; pattern learned, MakeViral tool is paid.
  Source: https://www.makeviral.ai/templates/village-love-ai-trend
- Learned Dec 18: Winter Fan — 10 s one-shot foggy rooftop whip to a
  green charpai, pink fans + hose water. Genre 4 seasonal meme;
  AI only, never shoot water+fan live. Flow reference+photo.
  Source: https://yetechnical.com/winter-fan-trend/
- Learned Dec 18: Christmas Ice Queen triple portrait — 17 s, same
  person at 3 scales (sky face / fur-coat snowflake / tiny village
  walker), slow zoom out. Triple-scale poster composition. Genre 5/8.
  Source: https://promptbeel.com/viral-christmas-ice-queen-ai-video-prompt/
- Learned Dec 18: Doomsday meme — one person plays both voices
  ("You like that?" / "Not really"), plain centre text. Genre 4;
  delivery IS the edit, zero grade.
  Source: https://www.hookstudio.ai/guides/how-to-make-the-doomsday-meme
- Learned Dec 19: Double Exposure AI portrait — small colour laughing
  self + giant B&W profile in one frame. Poster composition, fits
  pixxer too. Genre 8, AI-photo route.
  Source: https://trendingnowlive.com/posts/double-exposure-ai-photo-prompts-copy-paste
- Learned Dec 20: Inshallah One Day / 2027 Kaaba Door — 10 s, 2026
  door → 2027 door → Kaaba courtyard night walk, nasheed. Seasonal
  Islamic niche; the door IS the transition. Genre 5/7, template route.
  Source: https://puletech.com/inshallah-one-day/
- Learned Dec 20: Human Printer — 14 s one-take, person slides under
  a roller, life-size paper print pulled out. Illusion niche, genre 9;
  prompt route copyable, PoseLoop tool paid.
  Source: https://poseloop.app/blog/how-to-make-human-printer-ai-video
- Learned Dec 20: AI action photos, 8mm fisheye — worm's-eye
  step-over camera, sneaker sole foreground, hand to lens, architecture
  curves. Photo composition, genre 8, ChatGPT/Gemini prompt route.
  Source: https://timesofindia.indiatimes.com/technology/tech-news/after-the-1980s-ai-photo-trend-action-photos-are-taking-over-instagram-how-to-create-ultra-realistic-action-photography-for-stories/articleshow/136894203.cms
- Learned Dec 21: Stereo Hearts red-text — ~30 s, huge red lyrics
  behind the subject + music-player song list at left. Genre 1
  lyric-slam; text behind subject IS the depth. Template route.
  Source: https://promptpin.in/templates/stereo-hearts-capcut-template-link-viral-reel-edit/
- Learned Dec 21: Jingle Bell Brazil dance — 3 s freeze → beat-drop
  arm-cross/chest-tap/hand-to-mouth, blue room. Seasonal genre 4/8,
  dies after Christmas; freeze-then-drop hook is reusable.
  Source: https://dhanuksoftwares.com/blog/jingle-bell-brazil-dance-capcut-template/
- Learned Dec 22: Veeron Ke Veer Aa — burnt-orange saree, pallu forms
  a giant loop in the sky, 9 hard-cut shots/10 s, final stare.
  Mythology look, no text, fabric IS the effect. Genre 5, Flow route.
  Source: https://yetechnical.com/veeron-ke-veer-aa-trend/
- Learned Dec 22: Aae Ho Kaa Ho beach walk — black shutter opens →
  crash zoom → slow walk, white flashes on beat, teal grade. Genre
  5/9; shutter-open hook reusable anywhere. Flow one full-body photo.
  Source: https://yetechnical.com/aae-ho-kaa-ho-trend/
- Learned Dec 22: We Don't Dance — UK drill lead-swap: you rap
  centre, crew lines up, blue cartoon smoke wipes to white, solo
  ending. New niche; pattern learned, MakeViral tool paid, prompt
  copyable to Flow.
  Source: https://www.makeviral.ai/templates/we-dont-dance-ai-trend
- Learned Dec 22: Jau Tujhse Dur Dur typography-mask — first 5 s you
  show only inside cut-out words, star opens at 5 s to warm full
  video, side lyrics. Genre 1/9, text-as-window; rebuild in
  Alight/AntiGem (CapCut blocked in India).
  Source: https://gptseen.com/jau-tujhse-dur-dur-hangover-reel-template/
- Learned Dec 23: Shiva Milk Abhishek helicopter — 10 s one-take,
  smile → milk onto colossal Shiva forehead → tilt to crowd → milk
  face hold. Devotional niche, genre 5/9, Flow one photo.
  Source: https://vieditor.in/shiva-milk-abhishek-ai-video-prompt-viral-helicopter-trend/
- Learned Dec 23: Christmas Profile Decoration — tiny you climbs out
  of your DP, decorates your profile by hand, steps back smiling.
  Profile-UI niche, genre 9, Flow/Gemini screenshot + face photo.
  Source: https://preseteditor.net/christmas-instagram-profile-decoration-ai-video-prompt/
- Learned Dec 23: Villain Aura attitude — 15 s 16:9, 9 beats: legs →
  watch adjust → head-turn → sunglasses hero hold; text flips
  white/red. Genre 5/7, attitude niche.
  Source: https://www.surajspace.in/prompt.php?id=22
- Learned Dec 24: 24/25/26 calendar flip — 6–8 s, locked camera,
  paper calendar flips 24 → 25 → 26, lights/gifts/glow build per
  flip, final frame held 1 s. Numbers ARE the text; number-lock
  prompt (ban all other digits/month text) or digits melt. Genre
  7/9, Flow/Veo route, dies after Dec 26. Caption honestly:
  "once in 100 years" (1926/2026/2126), never "first time".
  Source: https://www.oneattempttest.in/2026/12/24-25-26-christmas-ai-video-prompt.html
- Learned Dec 24: La Bamba subway two-seat — 15 s, photo 1 sings
  loud (fists on beat, arm up), photo 2 beside them half-embarrassed
  laughing; first ~6 s quiet so the singing ambushes. Singer/
  sufferer contrast IS the joke; photo order = seat order. Genre 4,
  AI reference-video route; RapVideo tool paid ($1.74+ at 480p),
  pattern only, CapCut template versions exist (free claim
  unverified, CapCut blocked in India).
  Source: https://rapvideo.ai/blog/how-to-do-the-la-bamba-subway-ai-trend
- Learned Dec 24: Isekai AI anime-lead swap — photo redrawn as an
  anime character sheet first (front / full outfit / profile, in
  the clip's line work), then the anime edit remade shot-for-shot
  with that character as lead, original audio back on. Heart-hands
  band edit led (154k remakes Dec 23), then B&W manga squad,
  anime opening. Genre 1/5 anime niche; character-sheet-first is
  the reusable method. Tools paid (10 credits, $9.99 pack, no free
  trial on the checked site) — pattern learned, not a get.
  Source: https://aitrendvideo.io/blog/what-is-isekai-ai
- Learned Dec 24: Santa Caught on Camera / Santa Cam — one photo
  of your EMPTY room/door/yard, night-vision CCTV grade, REC +
  timestamp corner, Santa places gifts / eats cookie / "shh" to
  camera, 5–10 s, no speech. Your own home IS the hook; locked
  room, only the visitor moves. Genre 9/4, AI video route,
  Christmas-Eve seasonal; label AI, never pass as real footage.
  Source: https://fuzana.com/en/blog/trend-of-the-day/santa-caught-on-camera-ai-trend
- Learned Dec 25: Multiple Clone Effect — three identical copies
  of you in one scene, different poses/moves, same face/outfit.
  Distinct from reel 17 clone trail (echo repeats): here clones
  co-exist and interact. Genre 9, Flow reference video + one photo,
  identity-lock prompt.
  Source: https://promptseen.com/viral-multiple-clone-effect-ai-video-editing/
- Learned Dec 25: Jingle Bell HOOSTRAP transition — 12 s, 16
  slots / 6 looks repeated, black-flash hook (photo→black→photo,
  sound stops), red-outline cut-out grows at 2.7 s, B&W + red HA
  words + furry hat at 6.1 s, white-ray close. ~75,000 uses Dec 25.
  Black-flash + red-outline cut-out are reusable; bells die after
  Christmas. Genre 8/9, CapCut template (blocked in India — rebuild
  in VN/Alight/AntiGem).
  Source: https://promptseen.com/jingle-bell-jingle-bell-capcut-template/
- Learned Dec 25: K-On / kawaii filler edit — toughest/deadpan
  face cast into the sugary K-On! ending (hearts, cake walls, star
  over eye), 12 s 1:1, band stays, only centre star swaps.
  Contrast casting IS the joke; grumpiest photo wins. Genre 4
  anime niche. Tool paid (6–20 credits, $9.99 pack) — pattern only.
  Source: https://videoeffect.org/kawaii-filler-edit-ai-trend
- Learned Dec 25: AI manga-to-anime split — colour anime fight on
  top, B&W manga storyboard strip (3 slanted panels, screentone)
  underneath, strip swaps synced to cuts, ~30 s. Showing the
  storyboard IS the proof. Genre 5/10. Chain paid (~$9/clip Dec 18)
  — pattern only; AntiGem can stack strips under any clip.
  Source: https://www.atlascloud.ai/blog/tips/ai-manga-to-anime
- Learned Dec 26: Plush 6 & 7 crossing — 12 s, snowy night, teary
  plush 6 shakes hand / head pat, step over glowing red line, sky
  flips 2026→2027, smiling plush 7 in Santa hat walks on with you.
  Year as characters you say goodbye to; digits-lock + face-lock
  first. Genre 5/7, seasonal, Flow/Veo one photo, prompt free.
  Source: https://www.oneattempttest.in/2026/12/goodbye-2026-ai-video-prompt.html
- Learned Dec 26: Goku Saves — SSJ4 Goku flies into another anime's
  saddest death scene at the last second and stops it; title
  "SSJ4 Goku saves…", compilations + "which scene next?" poll.
  Fix-the-ending IS the hook. Genre 4/5 anime niche, AI video
  (Kling/Higgsfield named, paid) — pattern only, label AI.
  Source: https://www.trendrundown.com/x/what-is-the-goku-saves-ai-trend
- Learned Dec 26: 2027 Is Coming Buddy — 14 s deadpan walk-and-talk
  "stay single and get rich, loyalty doesn't work" → bass-drop
  smirk/nod at 10 s, golden-hour coat. Anti-sentimental New Year
  camp; speech-then-drop pacing reusable. Genre 7/4. Tool paid
  $9.99 — pattern only, rebuild with viral sound + own text.
  Source: https://trendtemplate.com/2027-is-coming-buddy-ai
- Learned Dec 26: Kangaroo Pouch — giant kangaroo opens pouch in
  supermarket, scoops you in (shrink to fit), head pops over rim,
  three hops down aisle, one continuous shot, no text. Absurd
  pickup IS the joke. Genre 9/4. Tool paid $4.99/$9.99 — pattern
  only, prompt copyable to Flow.
  Source: https://remakethetrend.com/trends/kangaroo-pouch-ai-trend/
- Learned Dec 27: What's Your Wish for 2027 / ATM — 8–12 s, calm
  wish selfie + question text, hard beat-drop cut to B&W CCTV ATM
  cash fountain, grin up at camera. Sincere setup / rude answer IS
  the joke; CCTV ugliness is the costume. Genre 4/7, Flow one photo,
  prompt free, generic unreadable notes only.
  Source: https://www.oneattempttest.in/2026/12/wish-for-2027-ai-video-prompt-guide.html
- Learned Dec 27: Fashion Show Front Row / mamacita — ~10 s, gown
  sweeps past lens, camera finds you seated front row, slow creep-in,
  smile/wink on "Ooh, mamacita!" No-performance template: photo IS
  the performance. Genre 8/4, CapCut template/AI photo-to-video,
  some templates paid — check before render.
  Source: https://stupiddope.com/2026/12/fashion-show-front-row-trend-explained/
- Learned Dec 27: Baki Prisoners crew lineup — 5 photos, low-angle
  group shot then 5 cold close-ups, slowed Megalomaniac; anime
  blue-gray 4:3 or photoreal black-studio 16:9 (Dec 23 wave).
  Crew-as-bosses IS the hook; slot order = close-up order. Genre
  5/4 anime niche. FavsLab paid $6.99 — pattern only, rebuild
  ChatGPT images + CapCut/Alight layers.
  Source: https://favslab.com/templates/baki-prisoners-meme-ai-trend
- Learned Dec 28: Lalala Pipipi green-lawn mood swing — 10 s,
  locked overhead, face huge on bright lawn: grumpy arms-crossed
  (0–2 s) → furious singing eyes shut (2–5 s) → fist shake (5–7 s)
  → innocent grin held (7–10 s). Camera lock + face lock; grin on
  last note IS the payoff. Genre 4/8, Flow one photo, prompt free.
  Source: https://www.oneattempttest.in/2026/12/lalala-pipipi-ai-video-prompt.html
- Learned Dec 28: Travel timeline map — 8 s flat pastel map from
  above, face in round marker rides a self-drawing blue line
  pin to pin (place-name tags only text), camera rises to whole
  route + marker bounce. Genre 3/10 travel niche; AntiGem can
  draw this flat version in code, no AI video needed.
  Source: https://greetprompts.com/articles/trending-ai-video-editing-prompts
- Learned Dec 28: Lil Tony Boogers Money white-room duo — 14 s
  one take, white cyclorama, high wide lens, lead + hype friend
  point/fan cash/toss bills on beat, palm-reach finale. White
  room makes green cash pop; duo slots = casting joke. Genre
  8/4 hip-hop flex. Tool paid $9.99 — pattern only, prompt to Flow.
  Source: https://trendtemplate.com/lil-tony-boogers-money-ai
- Learned Dec 28: Space jellyfish over your own sky — one photo
  of your street/rooftop, sky turns dusk, rocket point rises,
  glowing dome + streamers bloom over the known place. Known
  place + impossible sky IS the hook. Genre 8/9 space niche,
  AI video route; label AI, never pass as real sighting.
  Source: https://fuzana.com/en/blog/trend-of-the-day/space-jellyfish-ai-trend
- The deciding rule still holds: real footage → CapCut, drawn/text →
  AntiGem, generated footage → AI video. AntiGem fully does 29 of 80,
  partly 47.

Changelog — Dec 28, 2026 (daily discovery, cleared same day on Aseem's Dec 23 "nee ishtam" delegation): 4 patterns added to Trending now — Lalala Pipipi mood swing, Travel timeline map, Lil Tony white-room duo, Space jellyfish. Tool got: awesome-video-skills (MIT, created Dec 26, code-rendered film + check.mjs quality checker, Node/Chromium/ffmpeg local) cloned to skills-for-aseem/. Skipped: New Year Same Me sofa crawl — variant of plush/2027-buddy year-crossing.
Changelog — Dec 27, 2026 (daily discovery, cleared same day on Aseem's Dec 23 "nee ishtam" delegation): 3 patterns added to Trending now — What's Your Wish ATM, Fashion Show Front Row, Baki Prisoners. Skipped: 2026 Lake Jump — variant of climb/plush year-digits; nagara214/video-editing-as-coding — Blender 4.5+ desktop + paid video-renderer keys, licence NOASSERTION.
Changelog — Dec 26, 2026 (daily discovery, cleared same day on Aseem's Dec 23 "nee ishtam" delegation): 4 patterns added to Trending now — Plush 6 & 7 crossing, Goku Saves, 2027 Is Coming Buddy, Kangaroo Pouch. Skipped: BMW firework car reveal — variant of Mercedes/Lamborghini car-reveal aura flex.
Changelog — Dec 25, 2026 (daily discovery, cleared same day on Aseem's Dec 23 "nee ishtam" delegation): 4 patterns added to Trending now — Multiple Clone Effect, Jingle Bell HOOSTRAP transition, K-On/kawaii filler edit, AI manga-to-anime split. Skipped: awa-video-reel — variant of existing hands, needs paid Claude plan.
Changelog — Dec 24, 2026 (daily discovery, cleared same day on Aseem's Dec 23 "nee ishtam" delegation): 4 patterns added to Trending now — 24/25/26 calendar flip, La Bamba subway two-seat, Isekai AI anime-lead swap, Santa Caught on Camera. Skipped: Not The End of The Year CapCut template — variant of 2026 Moments / Leaving My Old Self year-flip.
Changelog — Dec 20–23, 2026 (daily discovery, cleared Dec 23 on Aseem's "nee ishtam" — Doom verdicts from now on): 12 patterns added to Trending now — Inshallah One Day, Human Printer, AI action photos, Stereo Hearts red-text, Jingle Bell Brazil, Veeron Ke Veer Aa, Aae Ho Kaa Ho, We Don't Dance, Jau Tujhse Dur Dur, Shiva Milk Abhishek, Christmas Profile Decoration, Villain Aura. Skipped: Don Moretti + motion-kit (Dec 20), 365/365 poster + Aeroplane Love Story + explainer-video dupe (Dec 21), NeoTechify video-editing-skill (Dec 22), Christmas Bathtub Santa + codingmoney/claude-video-editor (Dec 23) — dupes/variants.
Changelog — Dec 14–19, 2026 (daily discovery, local edit Dec 19, kept and pushed Dec 23 on Aseem's yes): 15 patterns added to Trending now — SRK dance-with-star, Game of Thrones 2026 vs 2027, Mass dialogue status, Snow Tunnel Pull-Out, Airplane Text Animation, Jatayu reveal, TV Se Bahar, Climb-the-2027-numbers, Invisible Riding, Girl Dad, Village Love letter, Winter Fan, Christmas Ice Queen, Doomsday meme, Double Exposure portrait. Tools collected: unparalleled-motion-design, code-video, mografy. Skipped: split-self handshake + ytb-edit-kit (Dec 14), Lamborghini flex + malenaaza/video-editor-skill (Dec 15), Mercedes Aura Flex + Orkas-VideoStudio (Dec 16), Rainbow Breath + vedit (Dec 17), Stop Asking Santa (Dec 18), Kangna Tera Ni + claude-video-editing-god-mode + motion-graphics-master-skill (Dec 19) — dupes/variants of existing patterns and hands.
Changelog — Dec 13, 2026 (daily discovery, Aseem: "Do accordingly"): Snowfall spin-and-point, Cinema Hall Funny reaction, and Leaving My Old Self bridge added to Trending now. Same batch skipped: Paal Dabba Aeroplane (dupe of B&W→colour flip), OpenChatCut (variant of existing hands — motion-film / claude-video-edit / HyperFrames).
Changelog — Dec 12, 2026 (daily discovery, learned Dec 13 on Aseem's yes): Step Into 2027/Burn 2026 and 2026 Moments seasonal templates added to Trending now. Same batch skipped: Car Aura Flex Walk (dupe of B&W→colour flip), MakeMyClip Editor (variant of existing hands). Hidden Typography in Architecture learned into pixxer §20.
Changelog — Dec 9, 2026: added reels 69–70 — 69 Higgsfield workshop announcement (no verdict), 70 gangadhar.online "12 looks" listicle (AI images first, then AntiGem assembles; prompts gated behind "comment EFFECTS", collection run Dec 9); genre map now covers 70 reels.
Changelog — Dec 9, 2026 (evening): added reels 71–77 — 71 3D Halloween skit (meme reframe), 72/73/75 Telugu/mythology explainers, 74 Clayface lyric-slam, 76 Telugu-dub localization, 77 pixel-art Islamic reminder (AntiGem-yes); genre map now covers 77 reels.
Changelog — Dec 9, 2026 (evening): added reel 78 — deepuuverse dancing-at-home vibe reel, caption keyword highlight (white + yellow); genre map now covers 78 reels.
Changelog — Dec 10, 2026: added reels 79–80 — 79 vivre.hinducollege Potter's Colony filmy edit (selective-colour red, comic-book treatment, partly), 80 sahilverma.ai box animations via Claude code prompts (partly; BOX prompt NOT obtained, no auto-DM after ~6 min); genre map now covers 80 reels.
Changelog — Dec 11, 2026 (daily discovery, learned Dec 12 on Aseem's yes): Sheet Lehar quilt-flip trend (genre 5, AI video) and Tujhe Main Pyar Karu horror→pink flip (genre 4, AI video) added to Trending now and pushed. Same batch: motion-film-skill v1.14.0 and claude-video-edit collected as tools (not patterns).
Changelog — Dec 9, 2026 (daily discovery): remembered, on Aseem's yes — earphones-and-smile Flow trend (genre 5) and AI sweater trend (new AI-photo niche); added to Trending now, local only, not pushed.
Changelog — Dec 8, 2026: added reels 65–68 — 65 ASCII eye (AntiGem-yes, feeds pixxer), 66 make-the-film skill (link already collected Dec 7), 67 paper-collage recipe (gated, followed + commented, auto-DM pending), 68 Baahubali/Higgsfield A/B test; genre map now covers 68 reels, Trending now rewritten.

Changelog — Dec 6, 2026 (evening): added reels 32–49 — AI-tool pitches folded into tutorial/how-to, kinetic-typography learn reels added to lyric-slam, 40/42/45 to cinematic slow, 46 to vibe, 47 as a text-only crossover; Trending now rewritten. Reels 41 (template) and 43 (promo teaser) fit no genre yet — watching for more before adding one.
Changelog — Dec 7, 2026: added Recreation route section (Aseem's idea) — reel in, route out, from the 49-reel feasibility verdicts.
Changelog — Dec 7, 2026 (midday): added reels 50–64 — feasibility questions answered per reel, 50/63 gated links noted, 53 AntiGem-yes, 54 partly (AI-generated 3D), 55 CapCut-only; genre map now covers 64 reels, Trending now rewritten. Reels 41 (template), 43 + 54 (promo teasers) still fit no genre yet — watching for more before adding one.

## Hard limits (do not work around them)

- The Concat socket edits the project's own files, never the project open
  on screen. Live watching the edit happen on screen is not possible; open
  the agent's project in the app after it finishes to review it.
- The app must be open on screen while the agent works (split screen
  works). The Automation toggle ON/OFF in Settings is the only control —
  no background running, by Aseem's decision. Toggle ON = server up while
  the app is open; OFF = server stopped.
- The agent's token is per-install and private. Never print it, never save
  it in a file or a skill. It lives in `~/.concat-token` (0600) on the
  phone only.
- Style capture is a profile + examples fed to the agent, not model
  fine-tuning.
