
## Seam

Unless printing in **Spiral Vase Mode**, every layer must start and end somewhere.  
This start/end point creates a visible artifact called a **seam** on the model surface.

This section provides tools to **control seam visibility, placement, and strength**.

---

## Seam Position

**Variable:** `seam_position`

Controlling seam position helps improve both **visual quality** and **mechanical strength**.

### Options

#### Aligned
Attempts to align seams along hidden or less visible areas of the model.

#### Aligned Back
Combines **Aligned** and **Back**:
- Prioritizes hiding seams away from the front
- Maintains intelligent placement across orientations  
- Ideal for models with a defined front (e.g., figurines)

#### Nearest
Places seam closest to the previous layer endpoint:
- Optimized for speed  
- Reduces travel  
- Acceptable strength  

#### Back
Places seam at the rear (minimum Y position):
- Good for display models with fixed orientation  

#### Random
Distributes seams randomly:
- Improves part strength  
- Reduces visible seam concentration  

---

## Modifiers

### Staggered Inner Seams

**Variable:** `staggered_inner_seams`

- Offsets internal seam positions across layers  
- Prevents seam stacking  
- Improves:
  - Strength  
  - Stress distribution  
  - Water-tightness  

---

### Seam Gap

**Variable:** `seam_gap`

Controls the gap between the start and end of a loop.

- Larger gap:
  - Reduces bulging  
- Smaller gap:
  - Improves visual continuity  

**Recommended:** `0–15%` (with tuned printer)

---

## Scarf Joint Seam

**Variables:**  
`seam_slope_type`, `seam_slope_conditional`, `scarf_joint_speed`, etc.

Smooths seam transitions by gradually adjusting extrusion.

### Advantages

- Reduces visible seams  
- Improves curved surface quality  
- Slightly increases seam strength  

### Disadvantages

- Slightly increases print time  
- Less effective on sharp edges  

---

### Scarf Joint Options

#### Type

- **Contour** → outer walls only  
- **Contour and hole** → outer + inner walls  

#### Conditional Scarf Joint

Applies only on smooth curves where seams are more visible.

---

### Key Parameters

- **Scarf Joint Speed**
  - Recommended: `< 100 mm/s`
- **Scarf Joint Height**
  - Controls vertical start of blending
- **Scarf Length**
  - Default ~20 mm works well
- **Scarf Steps**
  - Default: 10
- **Flow Ratio**
  - Recommended: 100%
- **Inner Wall Application**
  - Usually disabled unless needed

---

## Wipe Settings

### Role Based Wipe Speed

**Variable:** `role_based_wipe_speed`

- Matches wipe speed with feature speed  
- Recommended: **Enabled**

---

### Wipe Speed

**Variable:** `wipe_speed`

Used when role-based wipe is disabled.

---

### Wipe on Loop (Inward Movement)

**Variable:** `wipe_on_loops`

- Moves nozzle inward after loop completion  
- Helps:
  - Hide seam  
  - Reduce stringing  

---

### Wipe Before External

**Variable:** `wipe_before_external_loop`

- Performs de-retraction inside the model  
- Prevents visible blobs at seam start  

---

## Tips

There are two main seam strategies:

### 1. Hide the Seam

- Use:
  - Scarf seam  
  - Aligned / Back positioning  

### 2. Make Seam Clean & Consistent

- Tune:
  - Seam gap  
  - Wipe settings  
  - Pressure advance  

---

## Troubleshooting Seam Performance

Seam quality depends heavily on **extrusion control**.

Key requirements:
- Consistent extrusion start  
- Consistent extrusion stop  

---

## Troubleshooting Start of Seam

Common issues:
- Blob at start  
- Gap at start  

### Solutions

- Calibrate **Pressure Advance (PA)**  
- Increase travel speed & acceleration  
- Enable:
  - Wipe before external  
  - Retract on layer change  
- Reduce unnecessary retractions (2–4 mm threshold)

---

## Troubleshooting End of Seam

### Bulge at End

- Cause: Low pressure advance  
- Fix: Increase PA  

### Gap at End

- Cause: High pressure advance  
- Fix: Reduce PA  

### Additional Fix

- Adjust seam gap for fine tuning  

---

## Hardware Impact on Seams

- High-flow nozzles:
  - More oozing  
  - Worse seams  

- Smaller nozzles:
  - Better control  
  - Cleaner seams  

### Performance Ranking

1. Standard nozzles (best)
2. CHT nozzles
3. Volcano nozzles (worst seam quality)

---

## Wall Order Impact

Wall print order strongly affects seam visibility:

### Best Options

1. **Inner → Outer → Inner**
2. **Inner → Outer**

### Worst Option

- **Outer → Inner**

Reason:
- Reduces travel before outer wall  
- Maintains consistent nozzle pressure  

---

## Best Practices (Smartrix Defaults)

| Goal              | Recommended Settings                  |
|------------------|--------------------------------------|
| Best Appearance  | Aligned Back + Scarf Seam            |
| Strong Parts     | Random Seam + Staggered Inner Seams  |
| Clean Seams      | Wipe + Tuned Seam Gap + PA           |

---

## Related Settings

- Layer Height  
- Pressure Advance  
- Retraction Settings  
- Wall Ordering  