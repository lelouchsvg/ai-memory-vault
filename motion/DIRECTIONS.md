# App intro motion: 5 directions

Reference: the screen recording shared in the chat is a Flutter login reel (a logo morph on a blue field, then a wordmark, then a "Welcome Back" screen with a wave gradient). It is a good target for the feel. Our version should be original, not a copy of that reel's art.

## What the data says (and doesn't)

- **Reel engagement (from the recording's own overlay):** 4,756 saves vs 4,569 likes vs 58 comments and 89 shares. Saves outnumbering likes usually means people keep it as a reference, so the idea is worth copying as a pattern, not as a look.
- **Onboarding length:** Mobbin's study of 1,460 onboarding flows (986 apps) found the average app has 25 onboarding screens. Its conclusion is that the right length depends on what the app needs from the user, not on a universal rule. Source: https://mobbin.com/blog/the-long-onboarding-a-study-of-1-460-flows
- **Skip buttons:** Mobbin argues a skip suits apps where users already know their goal. Scandiweb recommends letting users skip at any step, but this is practice, not a measured result. Source: https://scandiweb.com/blog/user-onboarding-best-practices
- **Apple guidance:** The launch screen should look nearly identical to the first screen and must not delay people from getting in. Under Reduce Motion, minimize or remove animation. Source: https://developer.apple.com/design/human-interface-guidelines/launching.md and https://developer.apple.com/design/human-interface-guidelines/motion.md
- **Not verified:** I did not find a study that measures splash-screen animation effects on retention. Benchmark figures across vendor blogs conflict. Only an A/B test in our own app will settle whether an intro helps.

Design rules that follow from this: keep the intro under about 3 seconds, let any tap skip it, never block the first real action, and provide a Reduce Motion version.

## The 5 directions

1. **Liquid Mark (built: `intro-motion.html`)**
   Two gradient orbs merge through a gooey filter, split into the mark, the wordmark resolves from blur, and a glass card rises with "Welcome back". Apple-style: one shape, spring easing, and blur-to-sharp type. Best fit for the logo we are about to design, because the mark is the animation.

2. **Glass Reveal**
   A frosted-glass panel rises from the bottom, a light sweep crosses it, and the wordmark is revealed through the glass. Closest to visionOS and Control Center. Lower risk on performance, and easy to read at small sizes.

3. **Gradient Wave Handoff**
   An animated mesh-gradient wave (the look the reel relies on) flows into the login screen, so the intro and the first screen share one surface. Strongest continuity, but it needs a GPU-friendly shader or it stutters on older phones.

4. **Kinetic Type**
   The name animates letter by letter with spring physics on a dark field, with one accent word highlighted. Feels like an Apple event title card. The most copyable and the least dependent on a logo, so it works even if the logo is still in progress.

5. **Particle Assembly**
   Hundreds of particles drift in and settle into the logo shape. Playful and memorable, but the heaviest of the five, and the most likely to annoy users on repeat launches. Would need a skip and a once-per-install rule.

## Recommendation

Build direction 1 first. It is the one already made, it doubles as a logo test (the mark has to work when it is merged, split, and at rest), and it covers the Apple-style brief. Pair it with a skip, and show it only on cold start. Direction 4 is the fallback if the logo slips.

## Open items

- The brand name is a placeholder ("Memory Vault", set in `--brand-name`). Please confirm the real name.
- Colors are placeholders (`--accent-a`, `--accent-b`). These should come from the new logo.
- Real-device check still needed on iPhone (Safari) and a mid-range Android. The desktop render was checked in headless Chromium only.
