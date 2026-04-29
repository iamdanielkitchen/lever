# Lever — Design Document

The original spec for the app, lightly edited. Written before any code.

---

## 1. Premise

Most breathing apps fail in one of two ways. Either they're spa apps with twenty techniques, ambient music, journals, mood tracking, streaks, and a paywall — bloated to the point where the tool itself disappears under the product. Or they're stripped-down timers that don't teach the rhythm and don't take the user seriously when something matters.

Lever takes the opposite stance — **two protocols, one decision, no friction.** Calm down or charge up. That's it. The whole app is a tool you reach for in a specific state and put down 90 seconds to 10 minutes later. It's closer to a flashlight than a journal.

The user it's designed for is someone who's already bought into the science — they don't need to be sold on breathwork, they need a tool that respects their time and gets out of the way.

---

## 2. Positioning

| | Lever | Calm / Headspace | Wim Hof App |
|---|---|---|---|
| Sessions | Two protocols, deep | Hundreds, shallow | One protocol, deep |
| Frame | Tool | Service | Practice |
| Pricing | Free / open source | Subscription | Subscription |
| Onboarding | < 60 seconds | Multi-screen funnel | Account required |
| Audio | Optional, minimal | Mandatory, immersive | Voice-led |

Lever's defensible position is the discipline. Anyone can clone the protocols. Almost no one has the discipline to ship a breathing app with only two of them.

---

## 3. Naming

`Lever` — a small, deliberate input that produces a disproportionate output. That's exactly what these breathing protocols are. It also doesn't telegraph "wellness" or "spa" — it sounds like an instrument, which fits the positioning.

Alternates considered and rejected: *Tide* (too soft), *Switch* (too tech), *Bellows* (too literal), *Shift* (too generic), *Cyclic* (too clinical).

---

## 4. Information architecture

The entire app is **one screen of navigation.** The home screen has exactly three interactive elements:

1. **Calm** — large tappable zone, cool palette
2. **Charge** — large tappable zone, warm palette
3. **Quick sigh** — a small pill button below for the 30-second panic-button version

Plus a tiny gear icon in the corner for settings. That's the entire app surface area outside of session screens.

This is deliberate. When someone reaches for Calm, they're stressed. When they reach for Charge, they're groggy. Both states make decision-making expensive. The home screen should ask one question: *up or down?*

---

## 5. The two flows

### 5.1 Calm — physiological sigh

**The pattern:** inhale through nose → second smaller "top-off" inhale → long exhale through mouth. Repeat.

**Session lengths:** 30 seconds (3 cycles), 2 minutes, 5 minutes. Default is 2 minutes — long enough to actually work, short enough that the user doesn't bail.

**The visual:** a single soft orb in the center of the screen. The orb expands to ~78% during the first inhale, then snaps to 100% on the top-off (this snap is critical — it teaches the rhythm), then drains slowly over 5.5 seconds during the exhale. The breathing pattern is taught by watching the orb, not by reading instructions.

**The text:** rotates through three states only — "Breathe in" / "Top off" / "Breathe out". No coaching, no encouragement, no "you're doing great." The instruction text appears for ~1 second per phase and fades.

**The exit:** a small × in the top-left. Tapping it ends the session immediately, no "are you sure" prompt. Respecting the user's autonomy is non-negotiable.

### 5.2 Charge — cyclic hyperventilation with retention

**The pattern:** 20 deep breaths (1s in / 1s out) → exhale fully → hold lungs-empty for as long as comfortable → recovery breath (deep inhale, hold ~15s, release). Repeat for 1–3 rounds.

**Session lengths:** 1 round (~90 seconds), 2 rounds (~3 minutes), 3 rounds (~5 minutes). Default is 1 round — first-timers should not be defaulted into 5 minutes of cyclic hyperventilation.

**The visual:** same orb, different behavior. During breath cycles it pulses fully (1s expand to 100%, 1s contract to rest) — every breath is a complete visual cycle. The hold state is the most important visual moment: the orb goes still, glows steadily with a soft shimmer, and a count-up timer appears inside it. This is intentional — the user holds for as long as they comfortably can, and the app records how long that was. It's a personal benchmark, not a target imposed on them.

**The exit from hold:** tap the orb to release into the recovery breath. No haptic punishment for releasing early. Comfort is the ceiling, not the goal. Hard cap at 3 minutes for safety.

---

## 6. The breathing orb — visual language

The orb is the entire visual identity of the app. It deserves its own spec.

**What it must do:**
- Visibly distinguish the two-pulse rhythm of the physiological sigh (the top-off snap)
- Visibly distinguish the rapid pulse of cyclic breathing from the still-and-bright hold state
- Look credibly soft and physical, not like a CSS animation

**What it must not do:**
- Sparkle, particle-effect, or call attention to itself as a graphical flourish
- Use neon glow or lens flare effects (will read as cheap)
- Pulse to a beat or sync to music — the only thing it syncs to is the breath protocol

**Color states:**
- Calm: deep teal core (#1D9E75 → #88B5A1), against a near-black slightly-blue background (#050f0c)
- Charge: warm amber core (#BA7517 → #E8A14B), against a near-black slightly-warm background (#110704)
- The two states feel meaningfully different the moment the session screen loads. This is the felt experience of "I'm going somewhere different now."

---

## 7. Sensory layers — visual, audio, haptic

Each layer is independently toggleable.

**Visual:** always on.

**Audio:** off by default. Soft sine-wave tones generated via Web Audio API on phase changes. Different frequencies for inhale, top-off, exhale.

**Haptic:** off by default. On iOS uses the `<input type="checkbox" switch>` workaround for Safari 17.4+ (Safari has no Vibration API). On Android uses navigator.vibrate. Single-intensity tap on each phase change.

The default-off audio and haptics are deliberate. Spa-app-style mandatory ambient cues make the app feel like a product rather than a tool.

---

## 8. Safety design (Charge mode only)

Cyclic hyperventilation is not a casual technique. It can cause blackouts in or near water and lightheadedness while operating machinery. The app handles this seriously without being preachy.

**First-time gate (one-time):** before the first Charge session, three checkboxes that must each be tapped:
- I am not in or near water.
- I am not driving or operating machinery.
- I have no cardiovascular or seizure condition that makes hyperventilation unsafe for me.

The Begin button enables only when all three are checked. Annoying once; correct.

**Every session:** a 5-second pre-roll countdown with rotating reminders ("Sit or lie down" / "Not in or near water" / "Not while driving" / "Settle in" / "Begin breathing on 1"). The countdown is a forced pause that prevents accidental session starts.

**During hold:** if the user closes the app, the session does not auto-resume. Hyperventilation rounds should never start by surprise. Hard 3-minute cap on the lungs-empty hold.

**No medical claims, anywhere.** The app teaches two breathing protocols. Users do their own research on what they do.

---

## 9. Onboarding

Total length: under 60 seconds. No account. No email. No personalization quiz.

The design takes the position that breathwork apps are tools, not relationships. Open the app, see the two buttons, pick one. The first Charge session shows the safety gate; that's it.

---

## 10. What this app deliberately does *not* have

This list is the design. Anything below would be easy to add and would make the product worse.

- **No streaks, badges, or gamification.** Breathwork practiced under achievement pressure is the opposite of breathwork.
- **No social features.** Nothing to share, no leaderboards, no friend system.
- **No additional techniques.** The moment you add a third, you have to build a list, then a search, then categories — and the focus is gone.
- **No journaling or mood logging.** Other apps do that.
- **No content library, podcasts, or videos.** The home screen is two buttons. Forever.
- **No AI chatbot.** The protocols don't need explanation in-app; they need execution.
- **No accounts, sync, or cloud.** Local storage only. The user's data never leaves their device.
- **No subscription.** Open source. The user owns the tool.
- **No push notifications by default.**

The discipline of *not* shipping these things is the product.

---

## 11. The single concession to telemetry

Personal best hold time is tracked locally. Why this is permissible:

- It's the single most credible "did this work" signal the app can provide
- It's local-only, never synced, never compared to others
- It surfaces only when relevant ("New best") or quietly as context ("longest hold today: 0:45 · best 1:12")
- No graphs, no trends, no "consistency" metrics

Everything else stays off the surface. This is the only number the app keeps.

---

*Status: shipped. Live at [breathingcyclic.netlify.app](https://breathingcyclic.netlify.app).*
