# Lever

**Two breathing protocols. One decision. No subscription, no streaks, no third technique ever.**

[**→ Try it: breathingcyclic.netlify.app**](https://breathingcyclic.netlify.app)

A single-file web app that runs offline once loaded. The protocols are from Andrew Huberman's research — physiological sigh for calming down, cyclic hyperventilation with retention for charging up. That's the whole product.

---

## Why this exists

Most breathing apps fail in one of two ways. Either they're spa apps with twenty techniques, mood tracking, streaks, and a paywall — bloated to the point where the tool disappears under the product. Or they're stripped-down timers that don't teach the rhythm and don't take the user seriously when something matters.

Lever takes the opposite stance — two protocols, one decision, no friction. Calm down or charge up. The app is closer to a flashlight than a journal.

The user it's designed for already understands the science. They don't need to be sold on breathwork — they need a tool that respects their time and gets out of the way.

---

## What it does

| Mode | Protocol | When |
|---|---|---|
| **Calm** | Physiological sigh — two inhales through the nose, one long exhale through the mouth | Acute stress, before sleep, between meetings |
| **Charge** | Cyclic hyperventilation — 20 deep breaths, exhale fully, hold lungs-empty as long as comfortable, recovery breath | Morning alertness, pre-workout, low energy |
| **Quick sigh** | Three physiological sighs, 30 seconds | Right now, in pocket, no thinking |

The home screen has two interactive cards plus the Quick Sigh shortcut. That's the entire app surface area outside session screens.

---

## Tech

- **Single HTML file**, ~46 KB. No build step, no bundler, no framework.
- **Vanilla JS, CSS transitions, inline SVG.** No React, no Tailwind, no dependencies beyond Google Fonts.
- **Offline-capable** once loaded.
- **PWA-installable** — Add to Home Screen on iOS/Android runs fullscreen.
- **iOS audio** — primes `AudioContext` on user gesture so Safari's autoplay restriction doesn't silently block phase tones.
- **iOS haptics** — uses the `<input type="checkbox" switch>` trick (Safari 17.4+) since Safari has no Vibration API.
- **Wake Lock API** keeps the screen on during sessions.

---

## Run it

Use the live version at [breathingcyclic.netlify.app](https://breathingcyclic.netlify.app). Or:

```bash
git clone https://github.com/iamdanielkitchen/lever.git
cd lever
open index.html  # macOS
# or just double-click the file
```

To install on iPhone — open in Safari, tap Share, tap Add to Home Screen.

---

## Case study

This repo is also a documented design and build story:

- **[Design document](docs/design.md)** — the original spec, including the explicit list of features the app deliberately does not have
- **[Build journal](docs/build-journal.md)** — how it shipped in one extended Claude Opus 4.7 session, including three real bugs and what they reveal about AI-collaborative coding
- **[Screenshots](docs/screenshots/)** — home, session, settings

---

## What this app deliberately does not have

This list is the design. Anything below would be easy to add and would make the product worse.

- No streaks, badges, or gamification
- No social features or sharing
- No additional techniques — no box breathing, 4-7-8, alternate nostril
- No journaling or mood logging
- No content library, podcasts, or videos
- No AI chatbot
- No accounts, sync, or cloud
- No subscription
- No push notifications by default

The discipline of *not* shipping these is the product.

---

## Authors

Built by **Daniel Kitchen** ([The Diffusion Co.](https://thediffusion.co)) with **Claude** (Anthropic's Claude Opus 4.7).

Daniel held the design vision and the veto on every "what if we added…" temptation. Claude wrote the code, sourced the iOS audio and haptic workarounds, and caught its own SVG `className` bug. The whole thing shipped — design through deployment — in one Claude.ai conversation.

The build journal documents how the collaboration actually worked, including what each side held and where it broke.

---

## License

MIT. Use it, fork it, ship something better.

---

*Not medical advice. Cyclic hyperventilation should never be done in or near water, while driving, or by anyone with cardiovascular or seizure conditions for which hyperventilation is contraindicated.*
