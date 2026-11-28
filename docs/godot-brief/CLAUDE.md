# Project Rules for AI Assistants

Read automatically by Claude Code. Symlink it as `AGENTS.md` for Codex and other agents.

## What this project is

A bilingual (Egyptian Arabic first, English second) Godot 4 app with five touch-based mini-games for 2-year-olds. It will be published to the Apple App Store Kids Category and to Google Play's Designed for Families program. It works fully offline and collects no data.

- Product story: `docs/PRD.md`
- Build brief (engine choices, game specs, art and animation rules, release checklist): `docs/PROJECT_BRIEF.md`

## Hard rules: never break these

These are project values, not preferences. Breaking one needs the owner's explicit approval and a note in `docs/PROJECT_BRIEF.md`.

1. **No network.** Never use `HTTPRequest`, `HTTPClient`, `WebSocketPeer`, `StreamPeerTCP`, `PacketPeerUDP`, `ENetMultiplayerPeer`, `OS.shell_open`, or any other networking API. The app has no external links: the privacy policy and support email are shown as text in About. Do not load remote assets. The release Android build must not request `android.permission.INTERNET`.
2. **No third-party analytics, crash reporting or ads.** Before adding any Asset Library addon or GDExtension, read its source and confirm it makes no network calls. No Firebase, AdMob, Sentry, GameAnalytics or any SDK that phones home.
3. **No instrumental music.** Animal sounds, sound effects, nature ambience, spoken voice and a cappella cheers are fine. Background music, melodic jingles and instrument mechanics are not. This includes "celebration" sounds that are melodic.
4. **No fail states.** No red X, no buzzer, no sad sound, no "try again". A wrong move simply does nothing, or the object gently floats back.
5. **Egyptian Arabic first, English second.** Use the Egyptian dialect (مصري), not Modern Standard Arabic. Egyptian everyday numbers: واحد، اتنين، تلاتة. The app starts in Arabic.
6. **No text the toddler has to read inside games.** Parent screens (gate, settings, about) can have text. Games use pictures, sound and voice.
7. **No timers, scores, streaks, levels or unlocks.** Every game is a toy that is the same on day one as on day fifty.
8. **No in-app purchases, accounts, notifications or external links.** Settings sits behind the parent gate.
9. **Living things are real photographs; everything else is drawn.** Animals appear as photo stickers (white border, soft shadow) with real sounds and short real video clips. Objects, scenes and UI are bold flat vector drawings. The fox mascot is the one drawn exception. No AI-generated "photos" of animals, and no photos or videos of real people. Every photo, clip and sound has its source and licence in `CREDITS.md`. See brief §6.

## Tech stack

- Godot 4.x stable (pin the exact version in `project.godot` and README). GDScript only, with static typing everywhere.
- Renderer: **Compatibility** (best for low-end Android and older iPads).
- Orientation: landscape (`sensor_landscape`). Stretch mode `canvas_items`, aspect `expand`, base size 1920×1080.
- Autoload singletons: `Settings`, `Audio`, `Locale`, `Router` (see brief §4).
- Localization: Godot `TranslationServer` with a CSV in `i18n/strings.csv` (columns `keys,en,ar`). Voice clips live at `res://audio/voice/<locale>/<key>.ogg` and are loaded by the `Audio` autoload for the active language, using stable keys like `animal_cow`, `cheer_yay`.
- Persistence: `ConfigFile` at `user://settings.cfg`. Settings only, nothing else.
- Tests: GUT, run headless in CI.
- Lint and format: `gdtoolkit` (`gdlint`, `gdformat`).

## Code conventions

- Files and folders: `snake_case`. Classes: `PascalCase` with `class_name` only when other scripts need it.
- Every variable, parameter and return value is typed (`var speed: float = 120.0`, `func pop() -> void:`). Treat untyped declarations as errors (Project Settings → Debug → GDScript → `untyped_declaration` = Error).
- One folder per game: `games/<name>/` holds that game's scene, scripts and assets. A game never reaches into another game's folder. Games only talk to the autoloads.
- Prefer scenes plus small scripts over big scripts that build nodes in code.
- Signals go up, calls go down. Children emit signals; parents call methods on children.
- Use `Tween` (`create_tween()`) for code-driven motion and `AnimationPlayer` for authored character animation. Never animate by hand in `_process` when a tween fits.
- Use `CPUParticles2D` (not `GPUParticles2D`) so effects work the same on every device.
- Video: Ogg Theora (`.ogv`) through `VideoStreamPlayer` only, 480 px tall, 2–3 s, no music in the audio track. Photo stickers get gentle motion only (at most about 10% squash); strong distortion is for drawn things.
- Shared animal media lives in `media/animals/<id>/` (`sticker.webp`, `clip.ogv`, `sound.ogg`) so every game uses the same animals.

## Touch handling for toddlers

- Toddlers use several fingers, palms and fists at once. Every input handler must cope with multi-touch: use `InputEventScreenTouch` / `InputEventScreenDrag` and their `index`.
- Drag games follow only one finger (the first one down) and ignore the rest until it lifts.
- Tap targets are at least 120 px at the 1920×1080 base size. Be generous with hit areas: make them bigger than the visible art.
- Respond within one frame. Every touch on an interactive thing gives sound plus movement.
- Android back button: handle `NOTIFICATION_WM_GO_BACK_REQUEST`. In a game it goes home; on the home screen it does nothing. Set `application/config/quit_on_go_back = false`.

## Before saying work is done

1. Run `gdformat --check .` and `gdlint .`. Both must be clean.
2. Run the GUT tests headless: `godot --headless -s addons/gut/gut_cmdln.gd -gexit`.
3. Run the scene and check that it actually works, including the feel. Toddler games live or die on feel, so describe what you saw.
4. Run `scripts/check_no_network.sh`, which greps for the banned APIs in rule 1.

## Do not

- Add networking code or unvetted addons (see hard rules).
- Use 3D nodes. The project is 2D only, so a custom export template can strip 3D later to reduce app size.
- Commit source art from `art/source/`. Only optimised, game-ready files belong in `assets/` or `games/*/art/`.
- Hard-code parent-facing text. It goes in `i18n/strings.csv` with both `en` and `ar` filled in.
- Add melodic sounds of any kind (rule 3).
