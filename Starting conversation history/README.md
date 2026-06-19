# Yapping

A dead-simple iOS app for sending funny voice notes: pick a genre, hold one orb to record, and your voice is transformed into that genre (country, rock, chipmunks, …). Built native for iOS with on-device audio.

## Single source of truth

**[`YAPPING_CONTEXT.md`](./YAPPING_CONTEXT.md)** holds everything: the concept, name, sound-engine approach, design (the glowing orb, genres, record→waveform flow), roadmap, and open decisions. Always read it first.

## How we keep context up to date (read this)

This repo is our shared memory. Keep it current so anyone — and Claude — can pick up where the other left off.

1. **Before you start:** `git pull` to get the latest.
2. **When working with Claude (Cowork):** attach `YAPPING_CONTEXT.md` at the start of the session so Claude works from the newest version. (Or connect this repo folder so Claude reads it directly.)
3. **After any meaningful decision or change:** update `YAPPING_CONTEXT.md`, then commit + push:
   ```
   git add YAPPING_CONTEXT.md
   git commit -m "context: <what changed>"
   git push
   ```
4. **Keep it one file.** Don't fork the context into copies — edit the same `YAPPING_CONTEXT.md` so there's never a "which version is right?" moment.

## Collaborators

- Nathan (PM)
- (add your friend's GitHub username)

## Status

Design locked (glowing-orb direction). Next: trademark check for "Yapping", scaffold the Xcode project, get record → playback working, then tune the country/rock/chipmunks sound presets. See the roadmap in the context file.
