# Outlaws Texture Mod - Kay Body/Head

## Project Goal

Remove underwear (bra/panties) from the character body texture while maintaining correct skin color and seamless blending.

## Texture Files

All textures are DDS format (4MB each, 2048x2048).

### Body Textures

Base path: `kay body helix no tatoo with bra/baked/art/characters/characters/chr_body/chr_body_1_gold_kay/`

| File | Description |
|------|-------------|
| `chr_body_1_gold_kay_d_original.dds` | Original texture with bra/underwear (source of truth for skin color) |
| `chr_body_1_gold_kay_d.dds` | Current working result (underwear removed) |
| `chr_body_1_gold_kay_mask.dds` | Mask texture |

### Nude Reference

Base path: `kay body helix/baked/art/characters/characters/chr_body/chr_body_1_gold_kay/`

| File | Description |
|------|-------------|
| `chr_body_1_gold_kay_d.dds` | Full nude texture (has color shift issues - front is minor, back is severe) |
| `chr_body_1_gold_kay_mask.dds` | Mask texture |

### Head Texture

Base path: `kay head helix 2/baked/art/characters/characters/chr_head/chr_head_1_gold_kay/`

| File | Description |
|------|-------------|
| `chr_head_1_gold_kay_d.dds` | Head diffuse texture |
| `chr_head_1_gold_kay_mask.dds` | Head mask texture |

## Working Method (v18 - Successful)

### Root Cause of Previous Failures

The visible in-game seam was caused by **alpha channel mismatch**, not RGB color differences:
- Original bra/panties area: **alpha ≈ 255** (opaque)
- Original skin area: **alpha ≈ 210** (semi-transparent)
- When bra was replaced with nude skin, the alpha=255 was preserved, making the replaced area more opaque than surrounding skin → visible brightness difference in-game

11 previous attempts focused on RGB color correction (ratio, additive shift, histogram matching, LAB transfer, inpainting) — all failed because the real problem was alpha, not RGB.

### Steps

1. **Create diff-based mask**: compare original vs nude, `pixel_diff > 15`, fill holes, remove small components, dilate +18px
2. **Feathered blend mask**: gaussian blur sigma=20, hard 1.0 inside expanded mask, smooth falloff outside
3. **RGB color correction**: Affine transform `(nude - mean) / std * orig_std + orig_mean` using skin pixels near mask boundary (within 80px)
4. **Alpha correction** (THE KEY FIX): Interpolate alpha from surrounding original skin (sigma=100 gaussian) into the mask area. This replaces the bra's alpha=255 with skin-matching alpha≈210
5. **Composite**: `result = original * (1-feathered) + corrected_nude * feathered` for BOTH RGB and alpha
6. **Save DDS**: Pillow `pixel_format='DXT5'`, then block-merge with original (only replace blocks where pixel diff > 2.0 to avoid Pillow encoder artifacts)

### Key Technical Details

- Python: `/Users/lono/miniforge3/bin/python3` (has PIL, numpy, scipy)
- PIL can read DDS directly, write with `pixel_format='DXT5'`
- Pillow's DXT5 encoder differs from original NVIDIA NVT3 encoder → must use pixel-diff threshold block merging
- 84.3% of original texture pixels have alpha < 255
- Original skin alpha ≈ 210, bra alpha ≈ 255, nude alpha varies (200-242)

### Color Distribution Info

Shared skin pixels (3.5M, where both textures show skin):
- Hue: original 21.65° ± 4.3, nude 15.15° ± 13.2 (6.5° shift)
- R: original 119.8, nude 115.4
- G: original 78.6, nude 69.6 (biggest channel diff)
- B: original 55.5, nude 54.6

## Key Constraints

- DDS format: DXT5 compressed, 2048x2048, use Pillow with `pixel_format='DXT5'`
- **Alpha channel is critical** — the game uses alpha for skin transparency/blending. Must match surrounding skin alpha, not bra alpha.
- Color matching to the original texture is important but secondary to alpha matching
- Pillow DXT5 ≠ NVIDIA DXT5 — always use pixel-diff block merging
- Head texture exists separately and may need color matching with body

## Tools

- `/Users/lono/miniforge3/bin/python3` with PIL, numpy, scipy, cv2
- `magick` (ImageMagick) is NOT installed — use PIL for DDS conversion
- See `ATTEMPTS.md` for detailed log of 11 failed approaches
