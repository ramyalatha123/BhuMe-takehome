# Session 01 — BhuMe Take-Home Development

**Tool:** GitHub Copilot (VS Code)  
**Date:** June 15, 2026

---

## Understanding the Problem

**Me:** I've gone through the assignment on hiring.bhume.in. So the core idea is that old hand-drawn land maps were georeferenced onto satellite imagery but the fit isn't perfect — each plot's outline is shifted a few metres from the real field. I need to move each plot onto the real field and assign a confidence. Is my understanding correct?

**AI:** Yes, exactly. The key distinction to keep in mind is two types of "wrong":
1. **Placement issues** — shape is correct but shifted. Fixable by translation.
2. **Area mismatch** — the drawn shape doesn't match recorded area. NOT fixable by moving.

The area ratio (drawn area ÷ recorded area) is your main signal to tell them apart. Near 1.0 = placement issue, far from 1.0 = shape issue that should be flagged.

---

## Designing the Approach

**Me:** I ran the quickstart and the naive baseline (global_median_shift) gives IoU 0.713 with flat confidence. The calibration score is "—" because flat confidence carries no signal. What approach should I take to beat this?

**AI:** The baseline applies one median shift to every plot — which works because most of the error is a coherent village-wide drift. To beat it:

1. **Keep the global shift** as your foundation (it captures 80%+ of the error)
2. **Per-plot refinement** — after the global shift, use cross-correlation between the satellite imagery edges and the boundary hints to find a small local offset for each plot
3. **Meaningful confidence** — this is what they watch most. Use multiple signals:
   - Edge clarity in the imagery (clear field boundaries = higher confidence)
   - Cross-correlation strength (strong match = higher confidence)
   - Area ratio closeness to 1.0
   - Shift magnitude relative to plot size
4. **Flag** plots with extreme area ratios where moving can't help

---

## Area Ratio as a Discriminator

**Me:** How exactly should I use the area ratio to decide between correcting and flagging?

**AI:** The input.geojson has `map_area_sqm` (the polygon's drawn area) and `recorded_area_sqm` (the 7/12 record's cultivable area). Also `pot_kharaba_ha` (uncultivable land, in hectares).

Full extent ≈ recorded_area + pot_kharaba. So:
```python
total_recorded = recorded_area_sqm + (pot_kharaba_ha * 10000)  # ha → sqm
ratio = map_area_sqm / total_recorded
```

- ratio ≈ 0.8–1.2 → placement issue → correct it
- ratio < 0.4 or > 2.5 → shape mismatch → flag it
- Some plots have null records → proceed with less confidence

---

## Cross-Correlation Refinement

**Me:** How does the cross-correlation refinement work? I want to use the boundary hints to find a per-plot offset.

**AI:** The idea:
1. After the global shift, extract the satellite image patch around each plot
2. Compute edge magnitude from the satellite image (gradient-based)
3. Read the corresponding boundary hints patch from `boundaries.tif`
4. Use FFT-based cross-correlation between the two — this slides one over the other to find the best alignment
5. The peak location tells you the additional (dx, dy) offset in pixels
6. Convert pixels → metres using the imagery's pixel size
7. Clamp the refinement to ±12m to avoid wild jumps

The correlation strength (peak-to-sidelobe ratio) also gives you a natural confidence signal — a sharp peak means a clear match, a flat correlation means ambiguity.

---

## Confidence Calibration Strategy

**Me:** The document says calibration is what they watch most. How do I make confidence actually track accuracy?

**AI:** The key insight: confidence should be HIGH only when multiple signals agree the fix is correct:

```python
conf = base
conf += 0.3 * cross_correlation_strength   # strong edge match
conf += 0.15 if area_ratio near 1.0         # fixable problem
conf += 0.2 * edge_clarity                  # visible boundaries
conf += 0.05 if boundary_hints_available    # more information
conf -= penalty if shift_ratio is high      # risky for small plots
```

The shift-to-size ratio is crucial: a 10m shift on a 100m field is fine, but a 10m shift on a 20m plot (like a small house plot) risks overshooting entirely. Those should get LOWER confidence.

---

## Debugging the Malatavadi Calibration

**Me:** On Malatavadi, my initial Spearman was -1.0. Looking at the 3 truth plots, plot 1177 has highest confidence but worst IoU. It's a tiny plot (389 sqm ≈ 20×20m) and the 9.6m global shift almost halved its width. What's happening?

**AI:** Plot 1177 was already well-aligned (official IoU = 0.675) before we shifted it. The global shift destroyed it (IoU dropped to 0.178). It's essentially a "control plot" — already correct.

The fix: incorporate the **shift-to-size ratio** into confidence. For plot 1177:
- Plot dimension ≈ √389 ≈ 20m
- Shift magnitude ≈ 9.6m
- Ratio = 9.6/20 = 0.48 — very high!

Add a penalty: if ratio > 0.5, subtract 0.15 from confidence. This correctly gives plot 1177 the lowest confidence, which fixes the Spearman ordering.

**Me:** That worked! AUC went to 1.0 and Spearman became positive. The confidence now correctly identifies that the small-plot correction is our least reliable.

---

## Restraint Check Design

**Me:** The rubric mentions "restraint" — not moving plots that are already correct. How do I detect those?

**AI:** Two approaches:
1. **Edge alignment comparison**: Compute how well the original geometry aligns with boundary hints vs the shifted version. If original is better → keep it.
2. **Shift-ratio heuristic**: Small plots with large relative shifts are risky. Assign low confidence or flag them.

The challenge: boundary hints aren't always reliable (they're rough, especially under trees). So the shift-ratio approach is more robust for the general case.

In practice, for the hidden test set, having low confidence on small-shifted-a-lot plots means that even if we do move them, our calibration still reflects that we're uncertain. The grader will see: "candidate's high-confidence fixes are reliable, low-confidence ones are risky" — that's exactly what they want.

---

