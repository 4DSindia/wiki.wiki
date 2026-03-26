
## Precision

This section covers settings that improve **dimensional accuracy**, reduce artifacts, and enhance overall print quality.

---

## Slice Gap Closing Radius

**Variable:** `slice_closing_radius`

Cracks smaller than **2× this value** are automatically filled during slicing.

- Helps close small mesh gaps  
- Too high → reduces detail resolution  

> 🔗 Related: [[Resolution|quality_settings_precision#resolution]]

---

## Resolution

**Variable:** `resolution`

Controls how much the model geometry is simplified during slicing.

- Lower value:
  - Higher detail  
  - Slower slicing  
- Higher value:
  - Faster slicing  
  - Reduced detail  

> 🔗 Related: [[Arc Fitting|quality_settings_precision#arc-fitting]]

---

## Arc Fitting

**Variable:** `enable_arc_fitting`

Replaces multiple small line segments (**G1**) with arc commands (**G2/G3**).

> ⚠️ Ensure your firmware supports G2/G3

---

### Advantages

- Smaller G-code files  
- Faster uploads  
- Reduced firmware workload  
- Smoother curves (low-poly models)  

---

### Disadvantages

- Firmware compatibility issues  
- Slight path approximation  
- Higher CPU load on printer  
- May reduce surface quality on weak hardware  

---

### Tips

- Tune firmware arc resolution:
  - Klipper: arc settings  
  - Marlin: `ARC_SUPPORT`

> 🔗 Related: [[Printer Firmware Setup|setup_firmware]]

---

## X-Y Compensation

**Variables:**  
`xy_hole_compensation`, `xy_contour_compensation`

Used to compensate for material expansion/shrinkage.

> 🔗 Calibration: [[Flow Rate Calibration|calibration_flow_rate]]

---

### X-Y Hole Compensation

- Positive → larger holes  
- Negative → smaller holes  

Used for fitting parts (pins, screws, etc.)

---

### X-Y Contour Compensation

- Positive → larger outer dimensions  
- Negative → smaller outer dimensions  

---

## Elephant Foot Compensation

**Variables:**  
`elefant_foot_compensation`, `elefant_foot_compensation_layers`

Compensates for first-layer expansion caused by:

- Material weight  
- High bed temperature  
- Leveling issues  

---

### Behavior

- Layer 1 → 100% compensation  
- Gradually decreases over layers  
- Stops after defined layer count  

---

### Example (0.25 mm compensation)

| Layer | Compensation |
|------|-------------|
| 1    | 0.25 mm     |
| 2    | 0.125 mm    |
| 3+   | 0 mm        |

---

> 🔗 Related:  
- [[First Layer Settings|quality_settings_first_layer]]  
- [[Bed Leveling|calibration_bed_leveling]]

---

## Precise Wall

**Variable:** `precise_outer_wall`

Improves dimensional accuracy by adjusting wall spacing.

---

### Key Idea

Traditional slicing (Slic3r-based):
- Walls overlap slightly  
- Improves strength  
- Can reduce accuracy  

With **Precise Wall enabled**:
- No overlap between inner & outer walls  
- Better dimensional accuracy  
- Improved layer consistency  

---

> 🔗 Related: [[Wall Ordering|quality_settings_wall_order]]

---

## Precise Z Height

**Variable:** `precise_z_height`

Ensures final print height matches model exactly.

---

### Example

- Model height: 20.1 mm  
- Layer height: 0.2 mm  

Without feature → 20.2 mm  
With feature → 20.1 mm ✅  

Adjusts last few layers automatically.

---

> 🔗 Related: [[Layer Height|quality_settings_layer_height]]

---

## Polyholes

**Variables:**  
`hole_to_polyhole`, `hole_to_polyhole_threshold`, `hole_to_polyhole_twisted`

Improves circular hole accuracy using polygon approximation.

---

### Why It Works

- Circles → approximated as polygons  
- Straight segments print more accurately  
- Results in better hole dimensions  

---

### Benefits

- More accurate holes  
- Better fit for mechanical parts  

---

> 🔗 Related: [[X-Y Hole Compensation|quality_settings_precision#x-y-hole-compensation]]

---

## Best Practices (Smartrix Defaults)

| Goal                     | Recommended Settings                     |
|--------------------------|------------------------------------------|
| Maximum Accuracy         | Precise Wall + Precise Z Height          |
| Better Hole Fit          | Polyholes + XY Hole Compensation         |
| Clean First Layers       | Elephant Foot Compensation               |
| Faster Slicing           | Higher Resolution Value                  |
| Efficient G-code         | Enable Arc Fitting (if supported)        |

---

## Related Pages

- [[Layer Height|quality_settings_layer_height]]
- [[Seam Settings|quality_settings_seam]]
- [[Wall Ordering|quality_settings_wall_order]]
- [[Retraction Settings|quality_settings_retraction]]
- [[Travel Settings|quality_settings_travel]]
- [[Flow Rate Calibration|calibration_flow_rate]]
- [[Pressure Advance Calibration|calibration_pressure_advance]]
- [[Bed Leveling|calibration_bed_leveling]]