# Toddler Mini-Games: Godot Build Brief

**Status:** draft for the new Godot repo. Written 2026-11-28, from the Flutter project's PRD and design spec.
**Read with:** `docs/PRD.md` (the product story, copied unchanged from the Flutter repo). This brief covers *how* to build it in Godot. Where the two disagree, this brief wins and says why.

---

## 1. Why a rebuild, and what carries over

The Flutter version shipped four of five games, but two things held it back:

- **Animation was painful.** Tapping a bubble just removed it. Squash, bursts, idle wiggles and particles each had to be built by hand, so they never got done.
- **The art was weak.** It was low-contrast pastel, some characters didn't read clearly (the cow looked like a pig in a mask), and the "generate on a background, then cut it out" pipeline caused weeks of fringe and halo fixes.

Godot fixes the first problem directly: tweens, `AnimationPlayer`, particles, `Path2D` and shaders are built in. Section 6 fixes the second with a new visual rule: **living things are real photographs, presented as stickers; everything else is drawn.**

| From the Flutter repo | Carry over? |
|---|---|
| PRD (vision, users, games, values) | **Yes, unchanged.** Copy it to `docs/PRD.md`. |
| Hard rules (no network, no music, no fail states, Egyptian Arabic first…) | **Yes.** They're in the new `CLAUDE.md`. |
| Game designs | **Yes**, with Godot notes in §5. |
| Parent gate and settings design | **Yes** (§8). |
| Art | **No.** Animals become real photos; objects and scenes are redrawn in the new style (§6). |
| Audio | Nothing to carry: the Flutter repo's audio folders were empty. Produce it fresh (§7). |
| Flutter code, tests and tooling | **No.** |

---

## 2. Milestones

Each milestone ends with something playable on a real phone or tablet. Playtest with the child at every step: his reaction is the real test.

| # | Milestone | Done when |
|---|---|---|
| **0** | **Spike: Bubble Pop in Godot**, with project setup, new-style art for bubbles, pop burst, squash, sound. Also: one photo-sticker animal (e.g. the cow) on a drawn backdrop, with a tap that plays a short real video clip | It runs on an Android phone, popping bubbles *feels* great, and the cow sticker looks right next to drawn art. **Decision point:** if either doesn't feel clearly better than the Flutter version, stop and reconsider before going further. |
| 1 | App shell: home grid, return-home fox, parent gate, settings, Arabic/English switch, audio autoload | You can move between home, the gate, settings and Bubble Pop in both languages; settings survive a restart. |
| 2 | Media pass: photos, video clips and real sounds for the 7 animals (§6.3–6.5); drawn fox mascot, shapes, car, zoo and road backdrops (§6.6) | Animal lineup sheet approved; every photo passes the checklist; credits file complete. |
| 3 | Tap-to-Discover Zoo | Every animal has an idle motion, a tap reaction with its real video clip and sound, and its name spoken in both languages. |
| 4 | Shape Sorter | Drag, snap, celebrate and gentle return all feel good with messy toddler drags. |
| 5 | Finger Paint | 10-minute paint session with no slowdown on a low-end Android. |
| 6 | Drive the Vehicle | The car stays on the road however wild the drag; animals wave as it passes. |
| 7 | Release hardening (§11) | Both store builds pass the checklist; the release build has no INTERNET permission. |

---

## 3. Project setup (milestone 0)

1. Create the repo; add `CLAUDE.md` (from this folder), `docs/PRD.md`, `docs/PROJECT_BRIEF.md` (this file).
2. Create a Godot 4 project with the **Compatibility** renderer. Pin the version in README.
3. Project settings:
   - Display → Window: viewport 1920×1080, stretch mode `canvas_items`, aspect `expand`, orientation `sensor_landscape`.
   - Input devices → Pointing: keep `emulate_mouse_from_touch` on (handy for testing on desktop), but game code reads touch events directly.
   - Application → Config: `quit_on_go_back = false`.
   - Debug → GDScript → Warnings: `untyped_declaration` = Error.
   - Internationalization → Locale: fallback `ar`.
4. Install **GUT** for tests (from the Asset Library; it runs only in tests). Exclude `addons/gut/` from every export preset (Export → Resources → filters to exclude).
5. `pip install gdtoolkit` for `gdformat` and `gdlint`; add a pre-commit hook that runs both.
6. Add `scripts/check_no_network.sh` (§10) and run it in CI.

### Folder layout

```
project.godot
autoload/            settings.gd  audio.gd  locale.gd  router.gd
shell/               home/  parent_gate/  settings_screen/  ui/ (shared buttons, fox button)
games/
  bubble_pop/        bubble_pop.tscn  bubble.tscn  pop_burst.tscn  *.gd  art/
  zoo/  shape_sorter/  finger_paint/  drive/
shared/fx/           reusable effects: sparkle burst, confetti-stars, squash helper
audio/
  sfx/  ambience/  voice/ar/  voice/en/
fonts/               Baloo Bhaijaan 2 (Arabic + Latin, OFL licence, rounded and friendly)
i18n/strings.csv     keys,en,ar
media/              shared animal media used by several games:
  animals/<id>/      sticker.webp  clip.ogv  sound.ogg
art/source/          source art, original photos and raw video: NOT exported (add to export exclude filter)
CREDITS.md           source and licence for every photo, clip and sound
tests/               GUT tests, mirroring folder names
docs/
```

---

## 4. Architecture

Keep it small. There's no state-management framework: four autoloads and plain scenes.

| Autoload | Job |
|---|---|
| `Settings` | Loads and saves `user://settings.cfg` (`ConfigFile`): language, sound on/off, which games are enabled. Emits `changed`. |
| `Locale` | Wraps `TranslationServer.set_locale()`. Emits `locale_changed`. Has `format_digits(n: int) -> String` that returns Arabic-Indic digits (٠–٩) when Arabic is active. `TextServer.format_number()` can do this; a 10-character lookup table is a fine fallback. |
| `Audio` | Audio buses `Voice`, `SFX`, `Ambience` under `Master`. `play_sfx(name, pitch_jitter := 0.1)` uses a pool of about 8 players so rapid taps overlap. `play_voice(key)` loads `res://audio/voice/<locale>/<key>.ogg` and interrupts any voice already playing. `play_ambience(name)` loops and crossfades. Mute is `AudioServer.set_bus_mute(Master)`. |
| `Router` | `go_home()`, `open_game(id)`, `open_settings()` (goes through the parent gate). Swaps the current scene under one root and plays a soft fade. Handles the Android back button. |

**Game boundary:** each game is one scene under `games/<id>/`. The home screen knows only the scene path. Games never import each other; they use only the autoloads. A game can be deleted by deleting its folder and its line in the game list.

**Right-to-left layout:** set the root UI `layout_direction` to *Locale* so containers mirror automatically in Arabic. Godot's default text server shapes Arabic correctly. Bundle a font that has Arabic glyphs (Baloo Bhaijaan 2). To check RTL without switching language, use Project Settings → Internationalization → Rendering → `force_right_to_left_layout_direction`.

---

## 5. Games

Rules for every game: no text, no fail state, no timer, no score. The fox button for returning home sits bottom-left (mirrored in Arabic). **Every touch on something interactive gets three things: motion, sound and a visual flourish.** §9 has the animation rules.

### 5.1 Bubble Pop (milestone 0, the spike)
- Bubbles of different sizes and colours rise from the bottom with a gentle side-to-side sway (`sin` on x) and a slight wobble (scale pulse or wobble shader). Keep 6–12 on screen.
- **Tap detection:** in `_unhandled_input`, on every `InputEventScreenTouch` press, find the bubble under that finger (distance below radius × 1.3). Don't rely on `Area2D.input_event`: mouse emulation only follows the first finger, and toddlers use many.
- **The pop:** a squash tween (stretch wide for 0.05 s, then scale to 0 over 0.08 s) plus a burst scene at that spot (`CPUParticles2D`, `one_shot`, droplets in the bubble's colour, a few sparkles) plus a pop sound with random pitch 0.9–1.1. The burst frees itself when finished.
- Optional extra: every so often a bubble carries a small animal photo sticker, which floats down with its real sound when popped.

### 5.2 Tap-to-Discover Zoo
- A wide backdrop that scrolls horizontally (a `Camera2D` dragged by finger, with gentle inertia). A touch that moves less than about 20 px is a tap; more than that is a scroll.
- 7 animals: cow, bird, cat, dog, duck, elephant, sheep. Each is a **photo sticker** (§6) standing in a drawn scene.
- **Idle:** a gentle breathing loop (scale 1.00 → 1.02) and a slow sway (rotation ±2°), each animal on its own random timing so they never move in sync. Keep it subtle: big distortion looks wrong on a real photo.
- **On tap** (one sequence, about 3 s):
  1. The sticker hops (small squash, 0.1 s) and a few sparkles come out.
  2. It grows into a **rounded photo card** in the middle of the screen (white border, soft shadow) that plays the animal's **real video clip** with its real sound (2–3 s).
  3. The spoken name plays as the clip ends (`animal_cow` etc.), and a small name label for the parent fades in under the card.
  4. The card shrinks back into the sticker.
- Video in Godot: `VideoStreamPlayer` playing Ogg Theora (`.ogv`), the only video format Godot 4 supports. Theora has no transparency, so the clip always plays inside the card; round its corners by putting it under a `Panel` with `clip_children` enabled. Convert with `ffmpeg -i in.mp4 -vf scale=-2:480 -c:v libtheora -q:v 6 -c:a libvorbis -q:a 4 clip.ogv`.
- If a tap comes while a card is open, ignore it. Toddlers will tap repeatedly; the card should finish its moment.
- If an animal has no good clip yet, the tap falls back to a bigger hop + its real sound + the spoken name. The game still works without video.
- Calm ambience loop (birds, breeze).

### 5.3 Shape Sorter
- 3 shapes (circle, star, triangle), each chunky and brightly coloured with a face. 3 matching holes.
- Follow one finger only: the first finger down on a shape owns it until it lifts.
- When picked up, the shape grows to 1.1× and its shadow drops, so it feels lifted. While dragged, it tilts slightly in the direction of movement.
- **Snap:** if released within about 160 px of its hole (generous), tween it into the hole with an elastic ease, then a satisfying "thunk" + star burst + voice cheer. **Wrong place or released too early:** tween back home with a gentle back-ease. No sound beyond a soft whoosh.
- When all 3 are in: the holes do a small celebration (they bounce, confetti stars, "yay!"). After 2 s the shapes pop out and return home.

### 5.4 Finger Paint
- Full-screen canvas plus a palette strip of 6–8 big colour blobs. The selected blob is shown larger.
- **Drawing without slowdown:** draw into a `SubViewport` whose `render_target_clear_mode = CLEAR_MODE_NEVER`, so strokes build up in one texture instead of thousands of nodes. Each frame, draw only the newest segments (round brush stamps along the finger path). **Try this first in the spike's spare time**; the fallback is one `Line2D` per stroke, baked into an `ImageTexture` every ~20 strokes.
- Each finger paints its own line (multi-touch painting is fun).
- **Magic brush:** a sparkle and star `CPUParticles2D` follows the finger, and the line colour cycles through the rainbow.
- **Clear:** hold the clear button for 2 s. A ring fills around it as you hold, then the canvas wipes away with a whoosh.

### 5.5 Drive the Vehicle
- A winding road built as a `Path2D` / `Curve2D` over the backdrop; the car is a `PathFollow2D`.
- **Staying on the road** (the hardest part in Flutter) is built in: on drag, `curve.get_closest_offset(local_finger_pos)` gives the nearest point on the road. Only accept it if it's within about 300 px of the current `progress`, so the car can't teleport across a loop. Move `progress` there smoothly, and point the car along the road with `rotates = true`.
- The car bobs slightly and puffs exhaust while moving; small dust particles come off the wheels.
- Side animals (the same photo stickers as the zoo) hop, tilt toward the car and make their real sound when it passes them (an `Area2D` on the car). No video here; it would interrupt driving.
- The honk button (corner, big) makes the car hop + "beep beep" sound.
- At the end of the road: cheer, then the car does a little loop back to the start.

---

## 6. Visual style (replaces the old "storybook watercolour" direction)

### 6.1 The rule: living things are photos, everything else is drawn

| Real photographs (as stickers) | Drawn (bold flat vector) |
|---|---|
| Every real animal: the 7 zoo animals, the animals along the road, any animal in Bubble Pop | Bubbles, shapes, the car, the road, backdrops, buttons, particles, the home screen tiles' frames |

**Exception: the fox mascot stays drawn.** It's a character, not a lesson about real foxes, and a drawing can wave and react in ways a photo can't.

**No real people.** No photos or videos of identifiable people (children or adults), so there are no consent or privacy questions.

**Why photos for animals:** research with children around 15–24 months (DeLoache, Ganea and colleagues) found they connect a word to the real thing more easily from realistic pictures than from cartoons. A real cow helps the child recognise a cow at the farm, and gives a parent something real to point at and name in both languages.

**Why the sticker look:** a photo cut out and dropped onto a drawing looks like a messy collage. A thick white border and a soft shadow make it look deliberate, like a sticker in a book. The border also hides imperfect cutout edges, which was the biggest art problem in the Flutter project.

### 6.2 Drawn style
**Bold flat vector.** Chunky rounded shapes, **thick dark outlines**, saturated colour, very simple shading (one shadow tone at most). Objects that toddlers touch are bright; backdrops are clean and flat but calmer (lighter, less saturated, thinner or no outlines) so the stickers and objects stand out. Contrast is how toddlers find what to tap.

> **Deliberate change from the old spec:** the Flutter design said "no outlines on the character". This brief reverses that for drawn things, because outlines make them readable at a glance and keep AI output consistent.

#### Palette (drawn art)

| Role | Colour |
|---|---|
| Outline (warm dark brown, not black) | `#3B2416` |
| Fox orange | `#FF7A1A` |
| Sunny yellow | `#FFC93C` |
| Berry pink | `#FF4F8B` |
| Sky blue | `#4FC3F7` |
| Grass green | `#6CCB5F` |
| Grape purple | `#8E6CEF` |
| Cream (bellies, highlights, backdrop base) | `#FFF4E0` |

Backdrops use lighter tints of the same colours. At most about 6 colours per drawn object. Sticker borders are pure white `#FFFFFF`; sticker shadows are the outline colour at about 25% opacity.

### 6.3 Getting animal photos, clips and sounds

In order of preference:

1. **Your own.** Photograph and film the animals at a farm, the zoo or a village: real Egyptian animals your son actually sees, fully owned by you, and the sounds can be recorded on the same trip. Shoot each animal with a phone in landscape, in daylight, from the animal's eye level, against a plain background where possible. Film 10–20 s per animal so there's a good 2–3 s moment to cut out, ideally one where it makes its sound.
2. **Free stock** with licences that allow use in an app: Unsplash and Pexels (photos; Pexels also has video), Freesound filtered to CC0 (sounds). Record the source URL, author and licence of every file in `CREDITS.md`.
3. **Not AI-generated "photos".** They often get anatomy wrong (the old AI cow came out with the wrong number of legs), and a learning app showing a realistic animal with wrong anatomy is worse than a cartoon. AI tools are fine for *editing* a real photo (removing the background, extending the edges).

### 6.4 Making a photo sticker

1. Pick the photo: the whole animal in view, side or three-quarter angle, looking toward the camera or to one side, sharp, evenly lit.
2. Remove the background (remove.bg, Photoshop, or an equivalent tool). Clean up the edge by hand where fur or feathers look patchy.
3. Colour-match: adjust brightness, warmth and saturation so all 7 animals look like they were taken on the same sunny day. Slightly brighter and more saturated than real life suits the drawn world.
4. Add the sticker border: a white outline of about 12 px at final size, plus a soft drop shadow. Do this in a script (ImageMagick or Python) so every animal gets exactly the same border. An alternative is a Godot outline shader, but baking it into the image is simpler and cheaper on low-end devices.
5. Export as WebP with transparency, about 600 px tall for the zoo (around 100–200 KB each). Keep the full-size original in `art/source/`.
6. Face direction: decide one direction (e.g. facing left in English) and flip with `flip_h` where a scene needs the other.

**Video clips:** trim to 2–3 s, cut to the card's shape (e.g. 4:3), 480 px tall, convert to `.ogv` (§5.2). Aim for under about 600 KB each. Keep raw footage in `art/source/`.

**Animal sounds:** the real sound for each animal as OGG, trimmed with a short fade in and out, levels matched so the elephant isn't ten times louder than the duck.

### 6.5 Photo checklist (every animal, before it goes into the game)
- [ ] The whole animal is visible, with nothing cropped off (no missing feet or tail).
- [ ] Friendly look: calm face, no bared teeth, no aggressive stare, no injured or dirty-looking animals. Baby animals are great.
- [ ] Clean cutout: no leftover background, no halos; the white border is even all the way round.
- [ ] Matches the others: put all 7 side by side in `art/source/lineup.png` and check the size, angle, brightness and colour look like one set.
- [ ] Easy to spot: on a phone held at arm's length, the sticker stands out from its drawn backdrop.
- [ ] No people, no logos, no text, no watermark anywhere in the photo or clip.
- [ ] The clip has no music in its audio track (stock videos often do). Replace the track with the real animal sound if needed.
- [ ] Source and licence recorded in `CREDITS.md`.

### 6.6 Drawn art pipeline
1. Generate **vector (SVG) art on a transparent background** with a tool that supports it natively, such as Recraft (the `design-assets` skill is built around it). The SpriteCook plugin also generates and animates sprites and can place them into Godot; check that it connects in your local setup. **Never** generate on a coloured background and cut it out afterwards; that's where the old halo problems came from.
2. Use one fixed style prompt for every asset (keep it in `art/source/style_prompt.md`). Generate the fox first; then give it as a style reference for everything else.
3. The fox mascot is delivered as **separate parts** (body, head, ears, tail, `eyes_open`, `eyes_closed`). In Godot, nest them as `Sprite2D` nodes with each pivot at its joint and animate with `AnimationPlayer` (wave, blink, ear twitch).
4. Bring drawn art into Godot as SVG (set the import scale so it's sharp at 1920×1080) or as PNG exported at 2× size.
5. Checks: readable at arm's length on a phone; same outline weight across all drawn art; no watermark (the old art still has Gemini's sparkle mark), no text.

---

## 7. Audio plan

Everything is made or downloaded during development and stored in the repo. The app never fetches anything.

- **SFX:** CC0 packs (for example Kenney's audio packs, or Freesound filtered to CC0). Record each source and its licence in `audio/CREDITS.md`. Use WAV for short effects and OGG for longer ones.
- **Animal sounds:** real recordings, one per animal (§6.4), stored with the animal in `media/animals/<id>/sound.ogg`.
- **Ambience:** OGG loops (birds, breeze, water), soft volume.
- **Voice:** Egyptian Arabic and English, one OGG per key per language. Keys: `animal_cow`, `animal_bird`, `animal_cat`, `animal_dog`, `animal_duck`, `animal_elephant`, `animal_sheep`, `shape_circle`, `shape_star`, `shape_triangle`, `cheer_yay`, `cheer_wow`, `cheer_bravo`, `car_beep`. Generate temporary AI voices to unblock development; decide on human recording vs AI before release (open question carried over from the Flutter project).
- **Rule check:** listen to every clip once for anything melodic. A "ta-da" made with instruments is out; a person saying "yay!" is in.
- Apply ±10% random pitch to repeated SFX so rapid tapping doesn't sound robotic.

---

## 8. Shell: home, parent gate, settings

- **Home:** a grid of 5 big game tiles (each with its character art and a gentle idle bounce) plus one empty slot. The fox mascot sits in the corner, waving now and then. Settings is a small gear in the corner.
- **Parent gate:** "For grown-ups / لأولياء الأمور". A single-digit addition (e.g. 7 + 3), with 4 big answer buttons. Use Arabic-Indic numerals when Arabic is active. A wrong answer makes a new problem (no shaking, no error sound). Make it plain and calm on purpose: no sparkle, nothing that invites a toddler to keep tapping.
- **Settings:** language (Arabic / English), sound on/off, one switch per game (disabled games show dimmed on home and ignore taps), and About.
- **About:** version number, the privacy policy **shown as text inside the app** (it's postcard-short), and the support email shown as text. Showing these in-app means the app needs **no external links at all**, which keeps the no-network rule simple and gives Apple's parental-gate rule nothing to check.

---

## 9. Animation and feel rules ("juice")

These matter as much as the code. A game isn't done until it feels good.

1. **Three layers on every interaction:** motion + sound + visual flourish (particles, sparkles, a colour flash).
2. **Squash and stretch:** drawn things compress before jumping, stretch while moving fast, and wobble when landing. Keep the area roughly constant (wider means shorter). **Photo stickers get a lighter touch:** at most about 10% squash, small tilts and hops. Strong distortion makes a real animal look strange; the real video clip is where photos come alive.
3. **Easing:** use `TRANS_BACK` or `TRANS_ELASTIC` with `EASE_OUT` for arrivals, and `TRANS_SINE` for idle loops. Never use linear for character motion.
4. **Timing:** anticipation 0.05–0.1 s, main action 0.15–0.3 s, settle 0.2–0.4 s. Toddlers need the response *immediately*: start the motion and sound on the same frame as the touch.
5. **Nothing stands still:** every animal sticker breathes and sways gently, and the fox blinks and twitches, at slightly random intervals so they never move in sync.
6. **Safety:** no flashing faster than 3 times per second, no strong screen shake, no sudden loud sounds. Celebrations are warm, not overwhelming.
7. **Reuse:** put common effects in `shared/fx/` (sparkle burst, star confetti, squash helper) so every game feels like part of the same app.

Pop pattern for reference:

```gdscript
func pop() -> void:
	var burst := POP_BURST.instantiate() as Node2D
	burst.global_position = global_position
	burst.modulate = color
	get_parent().add_child(burst)          # burst frees itself when done
	Audio.play_sfx("bubble_pop")
	var t := create_tween()
	t.tween_property(self, "scale", Vector2(1.3, 0.75), 0.05)
	t.tween_property(self, "scale", Vector2.ZERO, 0.08)
	t.tween_callback(queue_free)
```

---

## 10. Testing and CI

- **GUT unit tests** for the logic: parent-gate problem generator (correct answers, 4 distinct choices, new problem after a wrong answer), `Settings` save and load, `Locale.format_digits`, the drive-game "no teleport" offset rule, and a smoke test that instantiates each game scene without errors.
- **No golden or screenshot tests.** They were costly in the Flutter project. Check RTL by looking at the screens with `force_right_to_left_layout_direction` on.
- **Manual playtesting** is the main test: with the child, and on the cheapest Android you can find.
- **CI (GitHub Actions)** with a Godot CI container or setup action: `gdformat --check`, `gdlint`, GUT headless, `scripts/check_no_network.sh`, and later an Android release export plus a permission check (§11).

`scripts/check_no_network.sh`:

```bash
#!/usr/bin/env bash
# Fails if any project script or scene uses a networking API.
set -euo pipefail
pattern='HTTPRequest|HTTPClient|WebSocket|StreamPeerTCP|StreamPeerTLS|PacketPeerUDP|TCPServer|UDPServer|ENet|MultiplayerPeer|UPNP|shell_open'
if grep -rnE "$pattern" --include='*.gd' --include='*.tscn' --include='*.tres' \
     --exclude-dir=addons --exclude-dir=.godot . ; then
  echo "Networking API found. This app must stay offline (CLAUDE.md rule 1)." >&2
  exit 1
fi
echo "No networking APIs found."
```

---

## 11. Release checklist

**Both stores**
- [ ] Apple Developer account ($99/year) and Google Play developer account ($25 once).
- [ ] Privacy policy hosted for the store listings (GitHub Pages is fine; the app itself shows the text offline).
- [ ] Screenshots and store text in Arabic and English.
- [ ] Age rating: Apple 5 & under; Google "Ages 5 & Under"; answer the rating questionnaires the same way on both.
- [ ] Final listen for melodic audio (including the audio tracks of every video clip); final look for any text the toddler is expected to read.
- [ ] `CREDITS.md` lists every photo, clip and sound with its licence; every stock licence allows use in an app. Show the credits in the About screen too.
- [ ] Check app size. Godot builds are bigger than minimal Flutter ones, and video clips add up (7 clips ≈ 3–4 MB). If too big: compress images (lossy WebP), lower the clips' quality setting, use OGG for long audio, and later build a custom export template with 3D and unused modules disabled.
- [ ] Test video playback on the cheapest Android you have: clips should start instantly and play smoothly.

**Android (Google Play, Designed for Families)**
- [ ] Export preset: **every permission unchecked**, especially INTERNET. Debug builds may add network permission for remote debugging; that's fine, but **check the release AAB**: `bundletool dump manifest --bundle app.aab | grep -i permission` must show no INTERNET.
- [ ] Target the API level Google Play currently requires; build an AAB; keep the release keystore safe and out of git.
- [ ] Data Safety form: no data collected, no data shared. Target audience: 5 & under. Families Policy declaration.

**iOS (App Store Kids Category)**
- [ ] Needs a Mac with Xcode to build and upload.
- [ ] iOS export preset privacy section: no tracking, no collected data. Open the generated `PrivacyInfo.xcprivacy` and check it: Godot fills in the engine's own "required reason" API entries; make sure nothing else is declared.
- [ ] App Privacy label: "Data Not Collected". Kids Category, age band 5 & under.
- [ ] No external links in the app (§8), so the parental-gate-for-links rule is met trivially; the settings gate still exists.
- [ ] Test on a real older iPad, not just the simulator.

**Tip for the store description:** suggest parents turn on Guided Access (iOS) or screen pinning (Android) so the toddler can't leave the app.

---

## 12. Open questions

- **Voice:** human Egyptian recording vs AI voice. Use AI placeholders until the zoo is playable, then decide by listening with the child.
- **Fox mascot:** does he get a name and a voice line on the home screen?
- **Own photos or stock:** a farm or zoo trip gives the best, most personal result; stock gets the spike going today. Fine to start with stock and replace animal by animal.
- **More real-world content later:** if the photo animals land well with the child, the same sticker + clip approach could extend to other real things (fruit, vehicles) in future games.
- **App size target:** measure after milestone 3, then decide whether a custom export template is worth it.
