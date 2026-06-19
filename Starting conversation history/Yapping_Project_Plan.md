# Yapping — Project Plan & North Star

**Owner:** Nathan · **Role:** PM (building on the side)
**Build method:** Vibe-coding with Claude across multiple sessions
**This doc:** The shared brain for the project. Re-attach it at the start of each new session for continuity. Update it as decisions get made.

Last updated: 2026-06-07 · **Name locked: Yapping** · **Design: single-orb direction (§3A)**

---

## 1. The one-liner

Record a voice note, run it through a "sound," send something funny. The hook: **yap anything in country / rock / chipmunks** — your voice, transformed into a genre, in two taps.

The whole product is one magic moment: **tap the orb → talk → it sounds hilarious/amazing → send.** Everything serves that moment.

---

## 2. Name — LOCKED

**Yapping.** Lowercase wordmark (`yapping`). Casual, funny, Gen-Z/alpha native, and it describes the action. Microcopy voice follows from it: "yap anything in country."

**Action item:** quick App Store + USPTO trademark check for "Yapping" in software/entertainment classes before spending on branding (display-name duplicates are fine on the App Store; a registered trademark in our category is the thing to avoid).

---

## 3. The sound engine (P0 — the whole ballgame)

The presets are now **genres/effects**, not artist impersonations — which is both more fun and legally cleaner.

- **Country** — twangy autotune, warm reverb, slight pitch-snap, a "live room" feel.
- **Rock** — grit/saturation, doubled/widened vocal, a touch of distortion and attitude.
- **Chipmunks** — pitch + formant shifted way up, fast, hyper. The crowd-pleaser.

All three are **classic, well-understood DSP** that runs locally in real time — no paid AI sound API, $0 per yap. Pitch/formant shifting and effects chains are exactly what [AudioKit](https://audiokit.io) (free, open-source, Swift-native) is built for; it ships near-zero-latency pitch and standard reverb/EQ/distortion nodes.

**Quality gate:** if the three presets aren't genuinely funny/delightful, nothing else matters. Prototype and tune the engine early, judge ruthlessly, don't build polish on a weak engine.

**Legal notes.** Genres (country, rock) are not protectable — safe. "Chipmunks" describes a generic pitched-up vocal effect, but *Alvin and the Chipmunks* is a trademarked franchise — so keep the preset as a generic effect, avoid any Alvin/character branding, art, or naming. ("Chipmunk" singular, as an effect, is the safer label if legal ever pushes back.)

**Out of scope for v1:** true ML voice cloning / converting to a specific real person's voice (heavy on-device, plus likeness + training-data legal problems). Park it.

---

## 3A. Visual design language — LOCKED (single-orb direction)

The entire app is **one living orb on pure black.** The orb is the brand, the record button, and the preset display all at once. Minimal text, maximum mood — inspired by the ChatGPT voice-mode aesthetic but more fun and colorful.

**The orb.** A circular, cloud-filled sphere (soft watercolor clouds drifting inside, gentle blur) with a colored glow halo on the black background. It is the record button: **tap to record** — the orb swells slightly and the clouds churn faster; the line reads "listening…". Tap again to stop. In the build, the churn intensity and glow track the **live mic level**.

**Genre = the orb's "weather" (color identity).** Selecting a preset pours its palette into the orb:
- **country** — warm honey-gold: light `#FFF1D6`, mid `#F2A33C`, deep `#5A3410`; clouds gold/orange `#FFC24A`, `#FF8A3C`; accent `#FFC24A`.
- **rock** — crimson + purple grit: light `#FFD7DC`, mid `#E23A4E`, deep `#1E0710`; clouds `#FF3B5C`, `#7A2FD0`, ember `#FF6A4A`; accent `#FF6B7E`.
- **chipmunks** — candy chaos: light `#FFE6F8`, mid `#FF5FC4`, deep `#3A1050`; clouds cyan `#4FE0FF`, pink `#FF5FC4`, yellow `#FFE24A`; accent `#FF8FD8`.

Orb fill = `radial-gradient(circle at 40% 32%, light, mid 55%, deep 100%)` + drifting blurred cloud blobs in the accent colors + `box-shadow: 0 0 60px <glow>`.

**Layout (single screen).**
- Black background, edge to edge.
- Top: real iOS status bar; below it a minimal row — hamburger (left), `yapping` (center, muted), `x` (right).
- Center: the big orb (~172px), and one line of copy beneath it: **"yap anything in {genre}"** (the genre word in the preset's accent color).
- Bottom: a row of small genre orbs (mini versions in each palette) with lowercase labels — `country · rock · chipmunks`. Selected one scales up; its label brightens.
- Home indicator.

**Type & copy.** Sans, lowercase, minimal. One headline line only ("yap anything in …" / "listening…"). No "your voice tonight," no clutter.

**Vibe.** Gen Z / Gen alpha: funny, lowkey-cool, premium-minimal. Black + colorful glow. Not gamey, not busy.

---

## 4. The build reality

1. **A native iOS app must be built and tested in Xcode on a Mac.** Loop: I write Swift → you paste into Xcode → you run → you report/paste errors → I fix. Mac confirmed ✅. You'll need Xcode (free) and eventually an **Apple Developer account ($99/yr)** to test on device and ship.
2. **Audio + the orb animation are the craft.** The DSP presets are tuned by ear together over several sessions; the orb (cloud motion, glow, mic-reactive churn) is a SwiftUI + Metal/Canvas-style effort. Both are iterative, not one-shot.

Tech stack: **SwiftUI** UI, **AVFoundation** for record/playback, **AudioKit** for the sound engine, on-device only.

---

## 5. MVP scope

**Goal:** the orb screen, working, with three genres you can actually hear, and share-out.

**In:** tap-orb to record; 3 genre presets (country, rock, chipmunks) that visibly recolor the orb and audibly transform the voice; preview/playback; export & share via the iOS share sheet; the minimal black-orb UI.

**Out (v1):** iMessage extension (Phase 3 — it's the hook, but extra surface), accounts/cloud/social feed, more than 3 presets, true voice cloning, Android.

**Done =** record a sentence, tap chipmunks, laugh, and text it to a friend who laughs too.

---

## 6. Roadmap

- **Phase 0 — Foundations:** this plan; name/trademark check; Xcode project scaffold; record → playback of raw audio.
- **Phase 1 — Sound engine (the real work):** AudioKit graph; build + tune country/rock/chipmunks by ear until they're genuinely funny. Quality gate here.
- **Phase 2 — The orb UI:** build the single-orb screen in SwiftUI, genre recoloring, mic-reactive churn, preview, share sheet. Test on your phone.
- **Phase 3 — iMessage extension:** record + transform + drop into a thread without leaving Messages. Reuses the Phase-1 engine.
- **Phase 4 — Polish & TestFlight:** icon, onboarding, more genres, beta with friends.
- **Phase 5 — Launch:** App Store, simple landing page, organic TikTok/IG seeding (the output is shareable content by design).

---

## 7. Risks & open questions

- **Sound quality is everything** — bad presets kill it. Prototype the engine first.
- **Name/trademark** — verify "Yapping" availability.
- **"Chipmunks" trademark** — keep it a generic effect; avoid the Alvin franchise's name/art.
- **Orb performance** — smooth cloud motion + glow on-device; keep it GPU-friendly.
- **Mic flattering** — presets must sound good on a phone mic, not a studio.
- **iMessage extension limits** (memory/lifecycle) — design the engine to be lightweight/reusable from the start.

---

## 8. Decisions locked

- ✅ **Name: Yapping** (lowercase wordmark). Trademark check pending.
- ✅ **Design: single cloud-orb on black** (§3A) — orb = brand + record button + preset display.
- ✅ **Presets are genres/effects:** country, rock, chipmunks. Copy: "yap anything in {genre}".
- ✅ **100% local DSP, no paid sound API.** Native iOS / SwiftUI + AudioKit.
- ✅ **Mac confirmed** — Xcode build loop unblocked.
- ✅ **v1 = orb screen + 3 genres + share.** iMessage in Phase 3.
- ⏳ Exact DSP recipes per genre (tuned in Phase 1).
- ⏳ Orb mic-reactive implementation (build into record state).

---

## 9. Next session

Bring: result of the **"Yapping" App Store / trademark check**. Then we:
1. Lock the name (pending check).
2. Scaffold the Xcode project.
3. Get record → playback of raw audio working end to end.

Then the fun: Phase 1 — make country, rock, and chipmunks actually funny.
