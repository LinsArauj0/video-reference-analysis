# Format: short fashion / product clip (no narration)

Use for silent or music-only product presentations, mostly ≤12 s (up to ~45 s is unvalidated). Validated on one sample (an 8 s single-take fashion clip). The extractor gives one 12-frame sheet for clips ≤12 s.

**Look for:** what is on screen at t≈0; angles shown (front / back / side / detail); the action timeline; garment facts visible (colour, cut, fabric behaviour, fit points); what is **not** shown (back, close-up, size/price text, call to action, audio); the last frame.
**Metric caution:** on a single take, cut count, visual change and loudness carry no structural information; write "n/a". A missing item is a gap only after checking whether the platform (e.g. a product card) covers it.

## Report skeleton (`ANALYSIS.md`)
Tag every claim `[E]` / `[H]` / `[A]`. Keep it ≤ ~1.2k tokens.
0. **Frame**: runtime, resolution, audio yes/no, setting, one line on what is shown. Mention encoder metadata only as unverified origin.
1. **Shot inventory** `[E]`: angles, framing, camera movement.
2. **Action timeline** `[E]`: table `t | action with the garment | frames`.
3. **Product facts shown / not shown** `[E]`.
4. **Hook and close** `[E]`: first frame and last frame.
5. **Transferable principles (≤5)**: mechanism → why `[H]` → how to apply. Copy-risk check ☐.
6. **Recommendations (≤3)** for the user's own clip: `change to test | based on [E] | expected effect [H] | how to test` (e.g. add a back or detail shot, text, closing beat).
7. **Original adaptation opportunities (≤3)**: mechanism → the user's own garment, setting or styling. No reference content, and no copying of a real person's likeness.
8. **Hypotheses to validate**: `H | supporting [E] | conf | metric`.
9. **Gaps**: fit, fabric and colour accuracy can't be judged from compressed stills; origin of the footage is unknown; platform labelling if AI-generated.

For multi-shot product edits (unvalidated), run with `--min-beat 0.8` and add a shot-order line (hero → detail → context) and shot length per garment.
