# Format: narrated documentary / explainer

Use when narration carries claims and the picture is mostly overlays, dissolves and illustrated scenes. Validated on one sample (a narrated science short).

**Look for:** how soon the question is answered; a visual planted in frame 1 and resolved later; the longest beat as a share of runtime and words; overlays (timelines, counters, labels) arriving in step with the narration; narration vs on-screen agreement; in-frame labels for illustrative graphics.
**Metric caution:** 0 hard cuts is not one shot; read the `boundary` column (soft = dissolve or move). Low visual change is normal here.

## Report skeleton (`ANALYSIS.md`)
Tag every claim `[E]` / `[H]` / `[A]`. Keep it ≤ ~1.8k tokens.
0. **Frame**: format, channel, runtime, goal (≤3 lines).
1. **Hook (0–5 s)**: first image (A1), when narration starts, when the answer or promise lands, any motion in 0–5 s, `[H]` scroll-stopping value (conf, test).
2. **Progression**: table `beat | t | function (claim / evidence / complication / mechanism / close) | new state | w/s | boundary`. Then the longest beat and its share. **Narration vs screen**: list numbers/claims that differ; check a second frame or the script before reporting a mismatch (counters can be mid-value).
3. **Pacing and transitions**: hard cuts, soft boundaries and overlay animation reported separately; pause share, w/s arc, loudness (descriptive only).
4. **Emotional engagement**: beat → cue `[E]` → emotion `[H]`.
5. **Payoff and close**: does the end answer the hook? callbacks? end card?
6. **Transferable principles (≤5)**: mechanism → why `[H]` → how to apply. Copy-risk check ☐.
7. **Recommendations (≤3)** for the user's own video: `change to test | based on [E] | expected effect [H] | how to test`.
8. **Original adaptation opportunities (≤3)**: mechanism → the user's own subject. No reference content.
9. **Hypotheses to validate**: `H | supporting [E] | conf | metric`.
10. **Gaps**: what these stills and metrics could not show.
