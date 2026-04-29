# Build Journal

How Lever shipped in one extended Claude Opus 4.7 session — what each side held, what broke, what made the workflow work.

---

## The setup

This was not vibe coding. The work happened in two distinct phases.

**Phase 1 — design before code.** Two design conversations established the product before any HTML existed: the two-protocol thesis, the home screen with one decision, the orb as the entire visual identity, the explicit list of features the app deliberately does not have. Roughly 70% of the eventual case study was written in prose before code shipped.

**Phase 2 — implementation.** Once the design was settled, code became the work itself. Disagreements were about CSS transitions and SVG quirks — not about whether to add streaks.

The reason this matters: the design discipline is the product. Anyone can clone the protocols. The hard part was deciding what *not* to ship, and that judgment came from understanding the user — someone who already buys into the science and wants a sharp tool, not a service.

---

## What each side held

**I held:**
- The product thesis — two protocols, one decision, no streaks
- The user model — who this is for and what they actually need
- The veto on every "what if we added…" temptation
- The decision to ship — when something was good enough to live with vs needing another pass
- Real-world testing on the actual device, including catching the broken animation bug

**Claude held:**
- HTML, CSS, JS code
- Sourcing technical workarounds — the iOS haptic switch-input trick, Wake Lock API mechanics, the AudioContext autoplay fix
- Catching its own bugs once they were observable
- Suggesting polish items I had not asked for — favicon, noscript fallback, pre-roll variation, off-screen positioning for the haptic input

The honest version — Claude is faster than I am at implementation details and at sourcing technical workarounds. I am better at product judgment and saying no. Neither of us could have shipped this in a single session alone.

---

## The bugs caught

### Bug #1 — the orb animation never fired

After building the orb-state machine for breathing transitions, the animation appeared completely broken in preview. The orb sat at default scale through every phase. JavaScript syntax check passed. HTML structure validated. No console errors. The CSS transitions were defined correctly.

The bug:

```js
// Doesn't work on SVG elements:
orb.className = 'orb s-cyc-in';
```

On SVG elements, `element.className` returns an `SVGAnimatedString` object — not a string. Assigning a string to it silently fails, with no error. The fix was one line:

```js
orb.setAttribute('class', 'orb s-cyc-in');  // works on both SVG and HTML
```

The pattern here matters more than the bug. Claude wrote the buggy line confidently. The syntax check missed it because the code was syntactically valid. The actual failure mode of LLM coding is not invalid syntax — it's plausibly-shaped code that fails at runtime in ways the model did not anticipate.

The lesson — AI iterates fast on implementation, but the human running the actual artifact is essential. There is no shortcut around testing the thing that ships.

### Bug #2 — the cyclic orb under-swung

After fixing the className bug, the cyclic breath orb worked but did not feel right. I asked Claude to make it expand and contract with the breath cadence. Reviewing the code, Claude noticed the orb was scaling 0.45 → 0.92 → 0.45 — never quite reaching full expansion, never quite returning to rest. Each breath was a slightly compressed range.

The fix — full swing, 0.4 → 1.0 → 0.4. Then on iPhone testing, I asked for more emphasis on the breath, so we pushed peak to 1.15, increased the core SVG radius from 70 to 80, tightened the gradient stops, and added a defined rim stroke. Each breath now reads as a clear visual cycle with a defined edge.

This was Claude catching a felt-quality issue from a vague directional ask. I knew the orb did not feel right but could not have named the scale values. Claude could.

### Bug #3 — the "(Android)" haptic label

Initially the Settings screen labeled the haptic toggle "(Android)" because Claude believed iOS Safari had no haptic API. When I asked whether iPhone haptics were possible, Claude searched, found the `<input type="checkbox" switch>` workaround introduced in Safari 17.4 (March 2024), and shipped it.

Pure information-currency case — Claude's training data was outdated on iOS Safari capabilities. A search corrected the model's belief. The fix followed.

What is revealing — I did not know about the trick either. Neither of us would have built it solo. The collaboration found it because I had reason to ask the question and Claude had the tools to answer it.

### Bug #4 — iOS audio silently blocked

After the haptic fix, audio still did not work in iPhone Safari. The `AudioContext` was being created lazily inside the breathing loop, well after the user's tap on Begin. iOS Safari treats this as autoplay and blocks it silently — no error, no console warning, just no sound.

The fix — a `primeAudio()` function called from the Begin tap handler. It creates or resumes the `AudioContext` while the user-gesture context is still active. The settings audio toggle calls it too, so the test ping fires immediately when sound is turned on.

This one I caught. Claude wrote the original audio thinking it would work, and only after I reported "no sound on iPhone" did Claude diagnose the autoplay restriction. Same pattern as bug #1 — plausibly-shaped code that fails at runtime, only visible from the device.

---

## What made the workflow work

**1. Design before code.** Two design conversations before code meant when the build started, we were not litigating product decisions in the middle of CSS transitions. The "no streaks, no subscription, no third protocol" rule was already locked in.

**2. Specific small asks beat vague big ones.** "Make the orb feel more alive during the pre-roll" worked. "Polish the app" would not have. The collaboration ran on focused, observable changes.

**3. Testing on the actual device.** The animation bug only surfaced when I ran the file in iPhone Safari. The audio bug too. Several smaller issues — file:// vs https://, share-sheet behavior, copy-as-text confusion — came from real-world testing. The model cannot substitute for hands on the artifact.

**4. Single-file architecture.** Shipping one HTML file with no build step had a non-obvious benefit — every iteration was a complete artifact. No "check the imports," no "did the bundler pick up the change." Save, refresh, observe. The feedback loop was tight enough for iteration to feel productive.

**5. Reading skill files first.** When the case study repo work began, Claude's first move was reading the relevant skill files for frontend design and document creation. Small workflow detail, real output difference.

---

## What I would do differently

- **Test on the actual device every iteration, not at the end.** The orb animation bug existed for an entire iteration cycle before I caught it. A 60-second test in Safari would have surfaced it immediately. Same with the audio bug.

- **Front-load the polish list.** The favicon, Apple touch icon, pre-roll rotation, and noscript fallback got bolted on in a final pass. Could have been spec'd up front and built once.

- **Decide on hosting earlier.** Several iterations went into Files-app share-sheet behavior trying to open a local HTML file in Safari, which does not work cleanly on iOS. Netlify Drop took 60 seconds and would have been simpler from the start.

---

## Stack and tooling

- **Claude Opus 4.7** — primary collaborator. Design conversation, code generation, debugging, case study writing.
- **Plain HTML, CSS, JS** — no React, no build step, no bundler. ~46 KB single file.
- **Netlify Drop** — drag-and-drop deployment, no account required for the basic version.
- **iCloud Drive + Files app** — initial transfer to phone before deciding on hosted version.
- **iPhone Safari** — primary testing target. PWA install via Add to Home Screen.

---

## Three observations on AI-collaborative development

**The model is best at the skilled-but-rote work.** CSS transition curves, ARIA attributes, the `<input type="checkbox" switch>` trick, the iOS `AudioContext` priming pattern. These are things a senior developer would know but find tedious. Claude does them fast and well.

**The human is best at saying no.** Every product decision in this app is a "no" — no streaks, no third protocol, no subscription, no journaling. The model will happily ship features. The constraint comes from the human.

**The good stuff is in the loop, not in either side alone.** Most bugs above were caught by collaboration. I noticed the orb was not moving, Claude diagnosed the SVG className issue. I asked "can iPhone do haptics," Claude found the iOS 17.4 trick. I reported no sound, Claude diagnosed the autoplay restriction. Neither side could have done it alone — and that is the actual deliverable of AI-collaborative work. Not "here is what AI made for you" but "here is what we could not have built apart."

---

*Repo: [github.com/iamdanielkitchen/lever](#) · Live: [breathingcyclic.netlify.app](https://breathingcyclic.netlify.app)*
