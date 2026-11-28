# Toddler Mini-Games: Godot Build Brief

**Status:** draft for the new Godot repo. Written 2026-11-28, from the Flutter project's PRD and design spec.
**Read with:** `docs/PRD.md` (the product story, copied unchanged from the Flutter repo). This brief covers *how* to build it in Godot. Where the two disagree, this brief wins and says why.

---

## 1. Why a rebuild, and what carries over

The Flutter version shipped four of five games, but two things held it back:

- **Animation was painful.** Tapping a bubble just removed it. Squash, bursts, idle wiggles and particles each had to be built by hand, so they never got done.
- **The art was weak.** It was low-contrast pastel, some characters didn't read clearly (the cow looked like a pig in a mask), and the "generate on a background, then cut it out" pipeline caused weeks of fringe and halo fixes.

Godot fixes the first problem directly: tweens, `AnimationPlayer`, particles, `Path2D` and shaders are built in. Section 6 fixes the second, and its fix would apply to either engine.

| From the Flutter repo | Carry over? |
|---|---|
| PRD (vision, users, games, values) | **Yes, unchanged.** Copy it to `docs/PRD.md`. |
| Hard rules (no network, no music, no fail states, Egyptian Arabic first…) | **Yes.** They're in the new `CLAUDE.md`. |
| Game designs | **Yes**, with Godot notes in §5. |
| Parent gate and settings design | **Yes** (§8). |
| Art | **No.** Redo it in the new style (§6). |
| Audio | Nothing to carry: the Flutter repo's audio folders were empty. Produce it fresh (§7). |
| Flutter code, tests and tooling | **No.** |

---

## 2. Milestones

Each milestone ends with something playable on a real phone or tablet. Playtest with the child at every step: his reaction is the real test.

| # | Milestone | Done when |
|---|---|---|
| **0** | **Spike: Bubble Pop in Godot**, with project setup, new-style art for bubbles, pop burst, squash, sound | It runs on an Android phone, and popping bubbles *feels* great. **Decision point:** if it doesn't feel clearly better than the Flutter version, stop and reconsider before going further. |
| 1 | App shell: home grid, return-home fox, parent gate, settings, Arabic/English switch, audio autoload | You can move between home, the gate, settings and Bubble Pop in both languages; settings survive a restart. |
| 2 | Art pass: fox mascot, 7 zoo animals as cut-out parts, zoo and road backdrops (§6) | Lineup sheet approved; silhouette and squint tests pass. |
| 3 | Tap-to-Discover Zoo | Every animal has idle, tap reaction, sound and name in both languages. |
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
art/source/          source art: NOT exported (add to export exclude filter)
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
- Optional extra: every so often a bubble carries a small animal or star that floats down with a little voice cheer when popped.

### 5.2 Tap-to-Discover Zoo
- A wide backdrop that scrolls horizontally (a `Camera2D` dragged by finger, with gentle inertia). A touch that moves less than about 20 px is a tap; more than that is a scroll.
- 7 animals: cow, bird, cat, dog, duck, elephant, sheep. Each is a **cut-out character** (separate parts, §6.4) with an `AnimationPlayer` holding:
  - `idle`: a breathing loop (scale 1.00 → 1.03), random blinks every 2–5 s, and a small ear or tail twitch.
  - `react`: hop with squash and stretch, plus a species-specific move (the cow's tail swishes, the elephant raises its trunk, the bird flaps).
- On tap: `react` + animal sound + spoken name after 0.3 s (`animal_cow` etc.) + a few hearts or sparkles. A small name label for the parent fades in over the animal and fades out.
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
- Side animals (reused from the zoo) play `react` + wave + sound when the car passes them (an `Area2D` on the car).
- The honk button (corner, big) makes the car hop + "beep beep" sound.
- At the end of the road: cheer, then the car does a little loop back to the start.

---

## 6. Art style guide (replaces the old "storybook watercolour" direction)

### 6.1 Style
**Bold flat vector.** Chunky rounded shapes, **thick dark outlines**, saturated colour, very simple shading (one shadow tone at most), big eyes with white catchlights, friendly faces. Characters are bright; backdrops are clean and flat but calmer (lighter, less saturated, thinner or no outlines). Contrast is how toddlers find what to tap.

> **Deliberate change from the old spec:** the Flutter design said "no outlines on the character". This brief reverses that, because outlines make characters readable at a glance and keep AI output consistent.

### 6.2 Palette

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

Backdrops use lighter tints of the same colours. At most about 6 colours per character.

### 6.3 Pipeline
1. Generate **vector (SVG) art on a transparent background** with a tool that supports it natively, such as Recraft (the `design-assets` skill is built around it). The SpriteCook plugin also generates and animates sprites and can place them into Godot; check that it connects in your local setup. **Never** generate on a coloured background and cut it out afterwards; that's where the old halo problems came from.
2. Use one fixed style prompt for every asset (keep it in `art/source/style_prompt.md`). Generate the fox first; then give it as a style reference for everything else.
3. Clean up and split into parts in Inkscape (free) where needed.
4. Bring into Godot as SVG (set the import scale so it's sharp at 1920×1080) or as PNG exported at 2× size.
5. Keep source files in `art/source/` (excluded from export).

### 6.4 Cut-out characters (for animation)
Every character is delivered as **separate parts**: body, head, each ear, each leg or arm, tail, plus `eyes_open` and `eyes_closed` (for blinking). In Godot, nest them as `Sprite2D` nodes with each part's pivot point at its joint (where an ear meets the head, where a leg meets the body), then animate rotation and scale with `AnimationPlayer`. Use `Skeleton2D` only if simple nesting isn't enough.

### 6.5 Quality checks (every asset, before it goes into the game)
- **Silhouette test:** fill it solid black. Can you still tell what animal it is?
- **Squint test:** on a phone held at arm's length, does it stand out from its backdrop?
- **Lineup sheet:** all characters side by side in `art/source/lineup.png`. Same outline weight, same eye style, same level of detail?
- No watermark (the old art still has Gemini's sparkle mark), no text, nothing scary (teeth, sharp claws, angry eyebrows).

---

## 7. Audio plan

Everything is made or downloaded during development and stored in the repo. The app never fetches anything.

- **SFX:** CC0 packs (for example Kenney's audio packs, or Freesound filtered to CC0). Record each source and its licence in `audio/CREDITS.md`. Use WAV for short effects and OGG for longer ones.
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
2. **Squash and stretch:** things compress before jumping, stretch while moving fast, and wobble when landing. Keep the area roughly constant (wider means shorter).
3. **Easing:** use `TRANS_BACK` or `TRANS_ELASTIC` with `EASE_OUT` for arrivals, and `TRANS_SINE` for idle loops. Never use linear for character motion.
4. **Timing:** anticipation 0.05–0.1 s, main action 0.15–0.3 s, settle 0.2–0.4 s. Toddlers need the response *immediately*: start the motion and sound on the same frame as the touch.
5. **Nothing stands still:** every character has an idle animation (breathing, blinks, small twitches) at slightly random intervals so they never move in sync.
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
- [ ] Final listen for melodic audio; final look for any text the toddler is expected to read.
- [ ] Check app size. Godot builds are bigger than minimal Flutter ones. If too big: compress images (lossy WebP in import settings), use OGG for long audio, and later build a custom export template with 3D and unused modules disabled.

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
- **App size target:** measure after milestone 3, then decide whether a custom export template is worth it.
