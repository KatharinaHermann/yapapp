# Yapping — Project Context

**Owner:** Nathan (PM, building on the side) · **Build method:** vibe-coding with Claude across sessions
**Purpose of this file:** the shared brain. Re-attach it at the start of every new session. Update as decisions change.

Last updated: 2026-06-08

---

## 1. What Yapping is

A dead-simple iOS app for sending funny voice notes. You pick a genre, hold one orb to record, and your voice is transformed into that genre. The magic moment is: **pick a vibe → hold → talk → it sounds hilarious → share.**

- **Name (locked):** `yapping` (lowercase wordmark). Casual, funny, Gen-Z/alpha native, describes the action. Microcopy follows from it: "yap anything in [genre]."
- **Action item:** quick App Store + USPTO trademark check for "Yapping" in software/entertainment classes before spending on branding.
- **Audience:** Gen Z / Gen alpha. Tone: lowkey-cool, premium-minimal, funny — never gamey or loud-for-its-own-sake.

---

## 2. The sound engine (P0 — the whole ballgame)

Presets are **genres/effects**, not artist impersonations — more fun and legally clean.

Genres explored: **country, rock, chipmunks** (the core three Nathan named) plus an expanded floating set used in the UI: **opera, jazz, drill, lullaby, k-pop**. Open decision: ship all eight or launch with country/rock/chipmunks.

Each genre is a classic DSP transform that runs **locally, in real time, $0 per yap**:
- country — twangy autotune, warm reverb, slight pitch-snap, live-room feel
- rock — grit/saturation, doubled/widened vocal, attitude
- chipmunks — pitch + formant shifted way up, fast, hyper (the crowd-pleaser)
- (others would be similar effect chains)

**Tech:** [AudioKit](https://audiokit.io) (free, open-source, Swift-native) handles near-zero-latency pitch + reverb/EQ/distortion. No paid AI sound API. **Quality gate:** if the presets aren't genuinely funny/delightful, nothing else matters — prototype and tune the engine early and judge ruthlessly.

**Out of scope for v1:** true ML voice cloning to a specific real person (heavy on-device + likeness/training-data legal problems).

**Legal notes:** genres (country, rock) aren't protectable — safe. "Chipmunks" should stay a generic pitched-up *effect*; avoid the *Alvin and the Chipmunks* franchise name/art. ("Chipmunk" singular is the safer label if needed.)

---

## 3. Build reality

- **Native iOS app, built/tested in Xcode on a Mac** (Mac confirmed ✅). Loop: Claude writes Swift → Nathan pastes into Xcode → runs → reports errors → Claude fixes.
- Need Xcode (free) and eventually an **Apple Developer account ($99/yr)** to test on device + ship.
- Stack: **SwiftUI** UI, **AVFoundation** record/playback, **AudioKit** sound engine, on-device only.
- The orb visual is a real-time shader effect (WebGL in the mockups; in the app it'd be **Metal / SceneKit / a shader-backed view** in SwiftUI).

---

## 4. Design language — LOCKED (final direction)

The screen is **pure black** with **one glowing orb** at center, **genre words floating around it**, and minimal text. Inspired by ChatGPT voice mode but more colorful and fun. We explored many orb treatments (waveform mark, liquid chrome, asperatus clouds, mercury, 3D glass) and **landed on a flat, colorful glowing orb** — no heavy 3D, no rocky texture.

### The orb (record button + brand)
- A **flat, mostly-circular glowing disc** on black. A soft radial fill from a light center to the genre color, with a faint grain/noise variation. **No 3D shading, no reflections, no border** — it melts seamlessly into its own glow.
- The orb **is the record button**: **hold to record**, release to stop. (Hold anywhere on the screen works.)
- **Idle:** still and calm.
- **While recording:** a soft, slow **glow pulse that fills the screen** and the outline **subtly reshapes**, both driven by the **amplitude envelope of the phrase "yap anything"** (syllable bursts: *yap … a-ny-thing*, looping). Tuned to be **gentle, not aggressive** (Nathan pushed back twice on aggressive motion — keep it subtle).
- **No rotation, ever.** Genre changes the **outline shape** by varying harmonic *amplitudes* (not phase — phase shifting reads as rotation, which we explicitly removed). Switching genres smoothly morphs the silhouette in place and recolors.

### Genre = color + shape + glow
Selecting a floating genre word:
- recolors the orb + its glow halo,
- subtly remorphs the outline to that genre's shape,
- updates the "yap anything in [genre]" line,
- floating words: the selected one is larger and tinted; **while recording, all the other genre words fade away and only the selected one stays.**

### Layout
- Top: iOS status bar; minimal row of `≡  yapping  ✕`.
- Center: the orb (the button). Light fills the whole space.
- Below orb: one line — **"yap anything in [genre]"** (genre word in its accent color).
- Genre words float slowly in a loose constellation around the orb (haphazard, gentle drift).

### After recording — the review screen
On release, **the orb collapses into a waveform** of the clip (in the genre's color), and these appear:
- a **play** button that sweeps a playhead across the waveform,
- a duration label,
- three options: **Re-record** (returns to the orb), **Edit**, **Share** (Share is primary, filled in the genre color).

### Palette (genre accent / tint / glow)
country `#FF9E6B` · rock `#A24BE0` · chipmunks `#FF6FC4` · opera `#9B6FE0` · jazz `#5A8FD0` · drill `#6FD08A` · lullaby `#9F9FE0` · k-pop `#FF6F9E`. (Word/label accents are lighter tints of these.) Background is pure black `#000`.

### Implementation notes (from the working mockup)
- Orb rendered on a full-screen canvas; aspect-corrected so the disc stays circular; glow alpha + radius scale with the audio amplitude (kept subtle: ~0.20–0.42 alpha, ~0.22 radius growth).
- Outline = base radius ~0.28 + small sum of `sin(2θ), sin(3θ), sin(4θ), sin(5θ)` with **per-genre amplitudes** (~0.01–0.04) at **fixed phase angles**; lerp amplitudes on genre change to morph without rotating.
- Recording amplitude = simulated "yap anything" envelope (gaussian syllable bumps); in the real app this is the **live mic level**.
- Motion is intentionally gentle/slow. Don't over-animate.

---

## 5. v1 scope

**In:** the black orb screen; hold-to-record; the core genres recoloring/reshaping the orb and transforming the voice; the record→waveform review screen with play + Share/Re-record/Edit; export/share via iOS share sheet.

**Out (v1):** iMessage extension (Phase 3 — it's the hook but extra surface), accounts/cloud/social feed, true voice cloning, Android.

**Done =** record a sentence, tap chipmunks (or country/rock), laugh, and share it to a friend who laughs too.

---

## 6. Roadmap

- **Phase 0 — Foundations:** this context; name/trademark check; Xcode project scaffold; record → playback of raw audio.
- **Phase 1 — Sound engine (the real work):** AudioKit graph; build + tune country/rock/chipmunks by ear until genuinely funny. Quality gate here.
- **Phase 2 — The orb UI:** build the black-orb screen in SwiftUI (shader-backed orb, genre recolor/reshape, gentle mic-reactive glow + outline, floating genres, the "yap anything in [genre]" line).
- **Phase 3 — Review screen:** orb→waveform, playback, Share/Re-record/Edit.
- **Phase 4 — iMessage extension:** record + transform + drop into a thread without leaving Messages. Reuses the engine.
- **Phase 5 — Polish & TestFlight:** icon, onboarding, more genres, beta with friends.
- **Phase 6 — Launch:** App Store, simple landing page, organic TikTok/IG seeding (the output is shareable by design).

---

## 7. Decisions locked

- ✅ Name: **Yapping** (lowercase). Trademark check pending.
- ✅ Presets are **genres/effects**; core three = **country, rock, chipmunks**. Copy: "yap anything in [genre]."
- ✅ **100% local DSP, no paid sound API.** Native iOS / SwiftUI + AudioKit.
- ✅ Mac confirmed — Xcode loop unblocked.
- ✅ Design: **flat colorful glowing orb on black**, genre = color + outline shape + glow, **hold-to-record**, gentle "yap anything"-driven pulse/reshape, **no rotation**, floating genres that collapse to the selected one while recording.
- ✅ **Record → waveform review screen** with **Play, Re-record, Edit, Share** (Share primary, genre-colored).
- ⏳ Ship all 8 genres vs. launch with country/rock/chipmunks.
- ⏳ Exact DSP recipes per genre (tuned in Phase 1).
- ⏳ Trademark check for "Yapping" + "chipmunks" effect naming.

---

## 8. Next session

Bring: result of the **"Yapping" App Store / trademark check**. Then:
1. Lock the name (pending check).
2. Scaffold the Xcode project.
3. Get record → playback of raw audio working end to end.

Then the fun: Phase 1 — make country, rock, and chipmunks actually funny.
