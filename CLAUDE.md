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

## Workflow

1. Use the **original** (`_d_original.dds`) as the base - it has the best skin color accuracy
2. Reference the **nude** texture for skin detail/anatomy under the underwear regions
3. Composite: paint nude skin details onto the original, matching the original's color tone
4. The nude reference has significant **hue/color shift** especially on the back - always color-correct to match the original

## Key Constraints

- DDS format requires ImageMagick (`magick`) for conversion to/from PNG for editing
- Color matching to the original texture is critical - the nude reference is NOT color-accurate
- Front of body: minor color difference between original and nude
- Back of body: large color difference between original and nude
- Head texture exists separately and may need color matching with body

## Tools

- `magick` (ImageMagick) for DDS <-> PNG conversion
- Python with PIL/numpy for pixel-level texture manipulation and color correction
