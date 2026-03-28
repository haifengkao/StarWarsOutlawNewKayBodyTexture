# Texture Color Matching Attempts Log

## Problem

Remove bra/panties from `chr_body_1_gold_kay_d_original.dds` using nude reference `kay body helix/.../chr_body_1_gold_kay_d.dds`. The nude reference has correct anatomy but **different skin color distribution** from the original.

### Key Measurements (shared skin pixels, 3.5M samples)

| Metric | Original | Nude | Diff |
|--------|----------|------|------|
| Hue mean | 21.65° | 15.15° | **-6.5°** |
| Hue std | 4.32 | 13.17 | +8.85 |
| R mean | 119.8 | 115.4 | -4.4 |
| G mean | 78.6 | 69.6 | **-9.0** |
| B mean | 55.5 | 54.6 | -0.8 |

User sees in-game: upper skin R≈103, replaced skin R≈124, creating a **R+21** horizontal seam.

---

## Attempt 1: Multiplicative ratio correction (v5)
- **Method**: Sample skin near mask boundary, compute `ratio = orig/nude` per channel, apply to nude
- **Result**: Boundary diff R±1 (looks good in verification)
- **Why it failed**: Ratio was computed from boundary skin (R≈124) which is DIFFERENT from the lower body skin (R≈100) that appears adjacent on the 3D model. The UV mapping places different texture regions side by side on the model.

## Attempt 2: Additive shift correction (v8)
- **Method**: Compute `shift = orig_mean - nude_mean` at boundary, interpolate inward
- **Result**: Boundary diff R±1 (verification looks good)
- **Why it failed**: Same UV mapping issue. The additive shift was computed from bright boundary skin, not the darker lower body skin that's actually adjacent on the 3D model.

## Attempt 3: Global histogram matching in HSV (v9)
- **Method**: Compute CDF of hue for shared skin in both textures, map nude CDF → original CDF
- **Result**: Hue diff reduced to -0.33° (from -6.5°)
- **Why it failed**:
  1. HSV histogram matching created bright/white artifacts on non-skin pixels
  2. Hue matching alone doesn't fix brightness differences

## Attempt 4: Global RGB histogram matching (v9b)
- **Method**: Per-channel CDF matching on shared skin pixels
- **Result**: Means matched, but R overshot (115→125, target 120)
- **Why it failed**: The histogram matching function `np.interp(src_cdf, ref_cdf, bin_centers)` consistently overshot. Root cause unclear - possibly edge cases in CDF interpolation.

## Attempt 5: Affine transform with local samples (v10)
- **Method**: `corrected = (nude - nude_mean) / nude_std * orig_std + orig_mean` using skin near mask boundary
- **Result**: Boundary diff R-2 G-1 B-1 (excellent in verification)
- **Why it failed**: Same fundamental issue as v5/v8. The "local" samples near the mask boundary have R≈124, but the 3D model places R≈100 skin adjacent to the replaced area. A single affine transform can't account for spatial variation.

## Attempt 6: Affine with lower body skin as target (v13)
- **Method**: Same affine transform but using lower body (y=400-700) original skin as reference instead of boundary skin
- **Result**: Lower body original skin average was R=120, not R=100 as expected
- **Why it failed**: The y=400-700 region includes various skin areas with mixed brightness. The average (R=120) is too high because it includes bright areas from the legs/arms UV regions that happen to be in that y-range.

## Attempt 7: Spatially-varying correction from boundary (v11)
- **Method**: At boundary skin pixels, compute `correction = orig - nude`, then spread inward using gaussian blur
- **Result**: Correction died before reaching mask interior (sigma too narrow) or averaged to wrong values (sigma too wide)
- **Why it failed**: Gaussian interpolation converges to global average for large sigma, losing local variation. For small sigma, the correction doesn't reach pixels far from the boundary.

## Attempt 8: Inpainted original color + nude detail modulation (v6, v12, v15)
- **Method**: Extrapolate original skin color into mask area (inpainting), use nude only for detail (luminance modulation)
- **Result**:
  - v6: detail modulation created dark artifacts where nude had very dark pixels
  - v12: iterative inpainting diverged (values went to 0 or 255)
  - v15: sigma=20 gaussian inpainting too narrow, left black bars in large mask areas
- **Why it failed**: Inpainting the original skin into a large mask (500+ pixels across) is fundamentally hard. Gaussian-based methods either average too widely or don't reach the center.

## Attempt 9: Zone-based separate corrections (v14)
- **Method**: Split mask into front_bra, front_panties, back_bra, back_panties zones, compute separate affine corrections per zone
- **Result**: Each zone matched its local boundary skin, but overall color still wrong
- **Why it failed**: Even with 4 zones, the skin color varies within each zone. The panties zone boundary skin (R≈116) is different from the skin at the center of the panties zone (R≈95-100).

## Attempt 10: Large gaussian inpainting (v17, sigma=300)
- **Method**: Huge gaussian blur to extrapolate original skin color, then per-pixel ratio correction of nude
- **Result**: Boundary seam reduced to 14.6% of points (from 100%), but still visible
- **Why it failed**: sigma=300 averages the entire body's skin, predicting R≈120 everywhere when the local skin color varies from R=95 to R=140.

## Attempt 11: DXT5 block merging issue
- **Discovery**: Pillow's DXT5 encoder produces different compressed blocks than the original NVIDIA (NVT3) encoder, even for identical pixel values. This caused color shifts in areas that should have been unchanged.
- **Mitigation**: Changed to pixel-diff threshold block merging (only replace blocks where actual pixel values differ by >2). This helped but didn't solve the fundamental color matching problem.

---

## Root Causes

### 1. UV Mapping Mismatch
The 2D texture boundary between modified and unmodified areas does NOT correspond to the visible seam on the 3D model. Areas far apart on the texture map appear adjacent on the 3D model. My 2D boundary-based corrections fix the wrong seam.

### 2. Spatially Varying Skin Color
The original skin color varies significantly across the body (R ranges from 95 to 143). Any global or semi-global correction that works for one area is wrong for another. Need per-pixel spatially varying correction, but computing it requires knowing the skin color UNDER the underwear, which is unknowable.

### 3. Large Mask Size
The diff-based mask covers ~17% of all pixels (not just bra fabric, but skin areas where original and nude differ by >15). This huge mask means lots of pixels need correction, and the correction must vary spatially over a large area.

### 4. Inpainting Limitation
Extrapolating the original skin color into the mask interior (inpainting) fails because:
- Small gaussian: doesn't reach mask center
- Large gaussian: averages away spatial variation
- Iterative diffusion: diverges or converges too slowly
- Need a proper PDE solver (Laplace equation) or multi-scale approach

---

## What Might Work

### A. Proper Laplace PDE Inpainting
Solve the Laplace equation (`∇²u = 0`) with Dirichlet boundary conditions (original skin values at mask boundary). This would properly extrapolate skin color into the mask, preserving local gradients. Needs scipy sparse matrix solver.

### B. Multi-scale Inpainting
1. Downsample texture to 64x64 → inpaint at this scale (trivial)
2. Upsample to 128x128, refine
3. Repeat up to full 2048x2048
This handles both large-scale gradients and local details.

### C. UV-aware Correction
If the 3D model's UV mapping data is available, use it to identify which texture pixels are adjacent on the model. Then correct specifically at those UV seams.

### D. Game Screenshot Feedback Loop
1. Deploy a test texture with grid markers
2. User takes in-game screenshot
3. Map screenshot pixels back to texture UV coordinates
4. Now we know exactly which texture pixels correspond to the seam the user sees
5. Apply targeted correction at those specific pixels
