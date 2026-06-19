# Lowkey — Project Plan & North Star

**Owner:** Nathan · **Role:** PM (building on the side)
**Build method:** Vibe-coding with Claude across multiple sessions
**This doc:** The shared brain for the project. Paste/attach it at the start of each new session so we keep continuity. Update it as decisions get made.

Last updated: 2026-06-07 · **Name locked: Lowkey — Voice Notes** · **Design language locked (§3A)**

---

## 1. The one-liner

Record a voice note, run it through a "sound" that makes you sound like a star, send it to friends. Fun, fast, lowkey.

The whole product is one magic moment: **talk → tap a vibe → it sounds amazing → send.** If that moment lands, we have an app. Everything else is in service of it.

---

## 2. The single most important decision (read this first)

You said you want voices "as close as possible to Mariah Carey / D'Angelo / Dylan, without copyright issues." Those two goals are in direct tension, so here's the honest version and the resolution we're going with.

**You cannot legally ship "sound exactly like Mariah Carey."** Two separate problems stack up:

- **Voice/likeness (right of publicity).** A person's voice is legally protected. Marketing a feature that recreates a named living (or recently deceased) artist's actual voice invites a lawsuit — this is well-trodden ground (Bette Midler v. Ford, Tom Waits v. Frito-Lay, and the wave of 2024–25 AI-voice cases). Naming a preset "Mariah" is the fast track to a cease-and-desist and App Store removal.
- **Training data.** True voice *cloning* (RVC/so-vits-style) needs recordings of that artist to train on. Using their copyrighted recordings as training data is its own infringement problem.

**The resolution: archetype presets, not artist clones.** We capture the *sonic characteristics* of a style — not a specific person — and give them original, evocative names. Think:

| Vibe (working name) | Evokes | What it actually does |
|---|---|---|
| **Diva** | Mariah-type | Bright, airy falsetto sheen; aggressive pitch-snap; lush reverb; subtle harmony/octave layer |
| **Velvet** | D'Angelo-type neo-soul | Warm low-mids, soft formant shift, plate reverb, slight pitch drift for "human" feel, doubled vocal |
| **Troubadour** | Dylan-type folk | Lo-fi EQ, tape warble, light pitch wobble, room mic character, harmonica-adjacent grit |
| **Choir** | Gospel stack | Multi-voice harmonization in key |
| **Robot** | Cher/T-Pain hard tune | 100% pitch-snap, zero glide, vocoder edge |

This is **legally clean, fully local, and shippable now.** We market it as "iconic vocal vibes," never as a named person. If marketing ever wants to wink at the reference, that lives in tweets and TikToks, never in the product or App Store metadata.

> **P0 reframed:** The sound engine's job is not "impersonate a celebrity." It's "make a regular person's voice instantly sound *produced and cool* in a recognizable style." That's an achievable bar — and honestly a better product.

---

## 3. Name — LOCKED

**App Store name: "Lowkey — Voice Notes." Brand: Lowkey.**

Why: "lowkey" *is* the product's personality — casual, self-deprecating, "lowkey sound like a star while sending a dumb voice note to the group chat." The "— Voice Notes" suffix differentiates from an existing small "Lowkey" app (App Store display names don't need to be unique — only bundle IDs do) and picks up search terms. *Highkey* was the runner-up but is more crowded (a social app, a CRM, a game studio, and the HighKey snack brand) and its meaning (loud/overt) fights the vibe. Keep "highkey sound like a star" as a marketing tagline.

**Remaining action item:** quick USPTO trademark search (tmsearch.uspto.gov) for "Lowkey" in software/entertainment classes before spending on branding. Duplicate App Store names are fine; a registered trademark in our category is the thing to avoid.

---

## 3A. Visual design language — LOCKED

The whole brand is one object: **a frosted-glass capsule containing a red→magenta gradient waveform.** It is simultaneously the record button, the logo, and (in solid form) the app icon. One mark, three jobs.

**The mark (record button + logo).** A glass capsule (pill) — `background: rgba(255,255,255,0.10)`, `border: 1px solid rgba(255,255,255,0.28)`, `backdrop-filter: blur(16px) saturate(1.3)`, inset top highlight + outer magenta glow `0 16px 48px rgba(255,20,120,0.34)`, fully rounded corners. Inside: a symmetric waveform of ~9 vertical bars (heights peaking at center: 18/34/54/38/60/38/54/34/18 px, 5px wide, 7px gap, radius 6px) filled with the brand gradient. **When recording, the bars react to the live mic input level** (replace the idle breathing animation with real amplitude). This live reactivity is the signature — the logo literally listens.

**App icon — solid.** Rounded squircle (`border-radius` ~24%), filled with the brand gradient, white waveform glyph centered, subtle top gloss. This is the App Store / home-screen version (icons can't do live glass blur, so they need a solid punchy shape).

**App icon — glass.** Dark frosted squircle with the gradient waveform — an alternate/in-app variant. Solid is the shipping icon; glass is for in-app contexts.

**Wordmark.** Lowercase `lowkey`, weight 500, tight tracking (~ -0.03em), cream/white. Lead glyph = a small glass version of the mark. Sentence case / lowercase always — never caps.

**Palette.**
- Brand gradient (the only accent): electric red `#FF2A3D` → hot magenta `#FF1E9C`. Used on the waveform, the active voice chip, send, and the glow.
- Screen background: dark, warm-to-magenta — `linear-gradient(178deg, #26101c, #160a11 52%, #0c070a)`, with a soft blurred magenta bloom (`#FF1E7A`, `blur(72px)`, ~40% opacity) behind the button.
- Text: `#F6F0F4` primary, `#C2B4BE` secondary, `#9A8E97` muted/labels.
- Quiet UI surfaces: `rgba(255,255,255,0.07)` circles for satellite controls.

**Type.** Serif (editorial, à la the "known/traded" reference) for emotional/display copy — the voice name and its italic descriptor. Sans for functional UI labels (iOS-native instinct). The voice name is the screen's headline.

**Layout — single, voice-forward screen.** Top: real iOS status bar + minimal `x / new note / ⋯` row. Then the editorial headline: kicker "your voice tonight" → big serif voice name → italic descriptor. Center: the glass waveform mark as the glowing record centerpiece, flanked by two quiet circular satellites (history left, send right), with "tap to record" beneath. Then a row of voice chips (active chip carries the gradient). Home indicator. Picking a voice recasts the whole screen.

**Voice names (cool, no artist/likeness risk).** Halo (bright, airy, sky-high) · Velvet (warm, slow, soul) · Smoke (low, raspy, late-night) · Chrome (sharp, tuned, electric) · Choir (stacked, holy, wide). v1 ships ~3–4 of these.

**Vibe target.** Gen Z / Gen alpha "lowkey cool but high quality" — understated, premium, glassy, restrained. Never gamey, never loud-for-its-own-sake.

---

## 4. The hard truth about the build method

You're vibe-coding this with me, which is great — I can write essentially all the Swift/audio code. But two realities to set expectations:

1. **A native iOS app must be built and tested in Xcode on a Mac.** I can't compile, run a simulator, or push to a device from here. The loop is: I write the code → you paste it into Xcode → you run it → you tell me what happened / paste errors → I fix. You'll need a Mac, Xcode (free), and eventually an **Apple Developer account ($99/yr)** to test on a real phone and to ship.
2. **Audio is the part where vibe-coding gets real.** Pitch/tuning is mature and I can lean on existing open-source DSP. The "sexy" presets are iterative tuning by ear — that's a you-and-me feedback loop over several sessions, not a one-shot generation.

If you don't have a Mac, that's the first blocker to solve before any code matters. (Alternatives like React Native/Flutter exist, but for a **native** iOS app with an **iMessage extension and serious local audio**, native Swift is the right call — don't fight it.)

---

## 5. Architecture (high level)

```
┌─────────────────────────────────────────────┐
│  Lowkey iOS app (SwiftUI)                     │
│                                               │
│   Record  ──►  Audio Engine  ──►  Preview     │
│   (AVAudioRecorder)   │          (play/redo)  │
│                       ▼                        │
│              ┌──────────────────┐             │
│              │  SOUND ENGINE     │ ◄── P0      │
│              │  (the moat)       │             │
│              │  • pitch correct  │             │
│              │  • formant shift  │             │
│              │  • harmony layer  │             │
│              │  • FX chain       │             │
│              └──────────────────┘             │
│                       ▼                        │
│              Export .m4a  ──►  Share Sheet     │
└─────────────────────────────────────────────┘
        │
        └──►  iMessage App Extension (Phase 2)
              record + apply vibe inside a thread
```

**Tech choices (current, validated):**

- **UI:** SwiftUI.
- **Recording/playback:** AVFoundation (`AVAudioEngine`, `AVAudioRecorder`).
- **Sound engine:** **[AudioKit](https://audiokit.io)** — free, open-source, Swift-native audio framework. It and AudioKit Pro already ship a real-time, near-zero-latency pitch-correction algorithm (tune to 144 scales, adjustable correction speed for natural→robotic), plus reverb/delay/EQ/variable-speed nodes. This is our fastest path to a great-sounding engine without an API bill.
- **Local, no API:** Confirmed feasible. Classic DSP (pitch correction, formant/EQ/reverb, harmonization) runs comfortably on-device in real time. We pay $0 per voice note.
- **Optional later — true ML voice conversion:** On-device neural voice conversion (DDSP-SVC, RVC, RT-VC) is advancing and *can* run on a phone, but it's heavier, fiddlier, and reintroduces the legal/training-data problems. **Explicitly out of scope for v1.** Park it; revisit only if DSP presets prove the concept and users beg for more.

---

## 6. MVP scope (what we're actually building first)

**Goal: bare MVP with a simple, sexy UI.** One screen, one magic moment.

**In:**
- One-tap record (hold-to-record or tap-start/tap-stop).
- A row of 3 vibe presets to start: **Diva**, **Velvet**, **Robot** (covers bright-tune, warm-soul, hard-tune — three clearly different "wow"s).
- Instant preview: tap a vibe, hear your processed note immediately. Switch vibes on the same recording.
- Re-record / discard.
- Export & share via the iOS share sheet (sends to iMessage, WhatsApp, etc. as an audio file).
- Clean, dark, tactile UI. Big record button, waveform, vibe chips. "Sexy" = minimal, one-thumb, satisfying animations.

**Out (deliberately, for v1):**
- iMessage extension (Phase 2 — it's the hook, but it's extra surface area).
- Accounts, cloud, social feed, sharing-in-app.
- More than ~3 presets.
- True artist voice cloning / ML conversion.
- Android.

**Definition of done for MVP:** You can record a sentence, tap "Diva," grin, and AirDrop/text it to a friend who also grins. Ship-to-yourself quality.

---

## 7. Roadmap

**Phase 0 — Foundations (this + next session)**
This plan, name/trademark check, confirm Mac+Xcode, scaffold the Xcode project, get a button that records and plays back raw audio.

**Phase 1 — The Sound Engine (the real work)**
Integrate AudioKit. Build the processing graph. Tune the 3 presets by ear together until they're genuinely fun. This is where most sessions go. **Quality gate: if the presets aren't delightful, nothing else matters — we don't move on.**

**Phase 2 — MVP UI & share**
Wire the sexy single-screen UI, preview switching, export, share sheet. Test on your own phone.

**Phase 3 — iMessage extension**
The differentiator. Record + apply a vibe + drop into the thread without leaving Messages. Reuses the Phase-1 engine.

**Phase 4 — Polish & TestFlight**
More presets, onboarding, icon, TestFlight beta with friends, gather reactions.

**Phase 5 — Launch**
App Store submission, basic landing page, organic TikTok/IG seeding (the product *is* shareable content).

---

## 8. Risks & open questions

- **Sound quality is the whole ballgame.** If DSP presets sound cheap, the app dies. Mitigation: prototype the engine *early* (Phase 1), judge ruthlessly, don't build UI on a bad engine.
- **Name availability** — "Lowkey" may be taken. Check before investing in branding.
- **No Mac = hard blocker.** Confirm hardware first.
- **iMessage extensions have constraints** (memory limits, their own lifecycle) — fine for our use but worth designing the engine to be reusable/lightweight from the start.
- **Latency vs. quality** on preview — AudioKit's near-zero-latency tuning helps; we'll process-then-preview rather than live-monitor for v1 simplicity.
- **Microphone quality** of everyday recordings — presets must flatter a phone mic, not assume a studio.

---

## 9. Decisions locked so far

- ✅ **Archetype presets, not named-artist clones** (legal + technical resolution).
- ✅ **100% local processing, no paid sound API.**
- ✅ **Native iOS / SwiftUI + AudioKit.**
- ✅ **v1 = bare MVP, single screen, ~3 presets, sexy UI. iMessage in Phase 3.**
- ✅ **Name: "Lowkey — Voice Notes"** (brand: Lowkey). Trademark check still pending.
- ✅ **Mac confirmed** — Xcode build loop is unblocked.
- ✅ **Visual design language locked** (§3A): glass waveform mark = button + logo + icon; red→magenta gradient; serif editorial type; dark magenta-bloom screen; voice-forward single-screen layout.
- ✅ **Logo = the glass waveform live-record button** (solid-gradient squircle as the App Store icon; lowercase `lowkey` wordmark).
- ⏳ Exact preset list & their sonic recipes (tuned in Phase 1).
- ⏳ Bars-react-to-live-mic implementation detail (build into the record state).

---

## 10. Next session: where to pick up

Bring: confirmation you have a **Mac + Xcode**, and the result of a quick **"Lowkey" App Store search**. Then we'll:
1. Lock the name.
2. Scaffold the Xcode project structure.
3. Get record → playback of raw audio working end to end.

Then the fun part: Phase 1, making your voice sound like a star.
