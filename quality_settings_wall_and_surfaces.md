# quality_settings_walls_and_surfaces

## Walls and Surfaces

This section controls how **walls, surfaces, and infill interactions** are printed.  
These settings directly impact:

- Surface quality  
- Dimensional accuracy  
- Overhang performance  
- Print strength  

---

## Walls Printing Order

**Variable:** `wall_sequence`

Controls the sequence of printing **inner and outer walls**.

---

### Inner / Outer

- Best for **overhangs**
- Inner wall supports outer wall

❌ Slightly worse surface finish due to wall compression  

---

### Inner / Outer / Inner

- Best **surface quality + accuracy**
- Outer wall printed cleanly (no interference)

❌ Slightly worse overhangs  
⚠️ Requires at least **3 walls**

> 🔗 Recommended: [[Precise Wall|quality_settings_precision#precise-wall]]

---

### Outer / Inner

- Good surface quality  
- Good dimensional accuracy  

❌ Visible seam inconsistencies  

> 🔗 Related: [[Seam Settings|quality_settings_seam]]

---

## Print Infill First

**Variable:** `is_infill_first`

Prints infill before walls.

### Advantages

- Helps support overhangs  

### Disadvantages

- Infill may push walls outward  
- Visible artifacts ("ghosting")

---

### Recommendations

Use with:

- [[Precise Wall|quality_settings_precision#precise-wall]]  
- Inner/Outer/Inner wall order  
- Reduced infill overlap  

---

## Wall Loop Direction

**Variable:** `wall_direction`

Controls extrusion direction of walls.

- Default: Counter-clockwise  
- Can be forced manually  

⚠️ Disabled in **Spiral Vase Mode**

---

## Surface Flow Ratio

Controls extrusion flow for surfaces and features.

---

### Includes

- Top / bottom surfaces  
- First layer  
- Outer / inner walls  
- Infill  
- Supports  

---

### Recommendations

- Default: `1.0`  
- Slightly reduce for smoother surfaces  

> 🔗 Calibrate first: [[Flow Rate Calibration|calibration_flow_rate]]

---

## Only One Wall

**Variables:**  
`only_one_wall_top`, `only_one_wall_first_layer`

Uses a single wall on small top surfaces.

### Benefits

- Better fill coverage  
- Useful for:
  - Text  
  - Small features  

---

## Threshold

**Variable:** `min_width_top_surface`

Defines minimum width to apply "one wall" logic.

- Prevents incorrect detection of top surfaces  

⚠️ Set to `0` if artifacts appear  

---

## Avoid Crossing Walls

**Variable:** `reduce_crossing_wall`

Prevents travel moves across walls.

---

### Benefits

- Reduces stringing  
- Improves surface quality  

### Tradeoff

- Slightly longer print time  

---

### Recommended For

- PETG  
- TPU  
- High-quality prints  

> 🔗 Related: [[Travel Settings|quality_settings_travel]]

---

## Max Detour Length

**Variable:** `max_travel_detour_distance`

Limits how far the printer detours to avoid walls.

- Value in mm or %  
- `0` = unlimited  

---

### Tuning

- Short → faster prints  
- Long → better surface quality  

---

## Small Area Flow Compensation

**Variable:** `small_area_infill_flow_compensation`

Adjusts flow dynamically for small areas.

---

### Benefits

- Prevents over-extrusion  
- Improves fine details  
- Better top surfaces on:
  - Letters  
  - Small shapes  

---

## Flow Compensation Model

Defines flow correction using value pairs.

---

### Format
0,0;
0.2,0.4444;
0.4,0.6145;
0.6,0.7059;
0.8,0.7619;
1.5,0.8571;
2,0.8889;
3,0.9231;
5,0.9520;
10,1;