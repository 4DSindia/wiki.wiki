# Strength Settings: Top and Bottom Shells

Controls how the **top and bottom solid layers (shells)** are generated.

These settings directly impact:
- Surface quality  
- Strength  
- Layer bonding  
- Print time  

---

## Shell Layers

**Variables:**  
- `top_shell_layers`  
- `bottom_shell_layers`  

Defines the number of solid layers on the top and bottom.

### Key Points
- Includes the **outer surface layer**  
- Printed over **sparse infill**  
- If calculated thickness is too low → slicer increases layers automatically  

### Recommendations
- Minimum: **3 layers**  
- More layers = better:
  - Strength  
  - Top surface finish  

---

🔗 Related:
- [[Layer Height]]
- [[Infill Settings]]

---

## Shell Thickness

**Variables:**  
- `top_shell_thickness`  
- `bottom_shell_thickness`  

Ensures a **minimum physical thickness** for shells.

### Behavior
- If layer-based thickness is too thin → layers are increased  
- Prevents weak thin shells at low layer heights  

### Notes
- `0` = Disabled  
- Shell thickness determined only by shell layers  

---

🔗 Related:
- [[Layer Height]]
- [[Wall Thickness]]

---

## Surface Density

**Variables:**  
- `top_surface_density`  
- `bottom_surface_density`  

Controls how dense the top and bottom surfaces are.

### Values
- `100%` → Fully solid  
- `<100%` → Sparse surface  

### Use Cases
- Aesthetic textures  
- Grip surfaces  
- Lightweight designs  

---

🔗 Related:
- [[Infill Density]]
- [[Surface Finish]]

---

## Infill/Wall Overlap

**Variable:** `top_bottom_infill_wall_overlap`

Controls overlap between infill and walls.

### Purpose
- Improves bonding between:
  - Walls  
  - Top/bottom infill  

- Reduces:
  - Gaps  
  - Pinholes  

### Recommended Value
- **25% – 30%** of infill line width  

---

### Tip
Check **Monotonic Line** vs other patterns for better surface finishing.

---

🔗 Related:
- [[Infill Settings]]
- [[Wall Settings]]

---

## Surface Pattern

**Variables:**  
- `top_surface_pattern`  
- `bottom_surface_pattern`  

Defines the pattern used for top and bottom surfaces.

### Behavior
- Applied only to the **outermost shell layer**  
- Inner layers use **Internal Solid Infill Pattern**  

---

### Available Patterns

- **Concentric**  
- **Rectilinear**  
- **Monotonic**  
- **Monotonic Line** ⭐ *(Recommended for top surfaces)*  
- **Aligned Rectilinear**  
- **Hilbert Curve**  
- **Archimedean Chords**  
- **Octagram Spiral**  

---

### Pattern Insights
- **Monotonic Line** → Best surface finish  
- **Concentric** → Good for curved objects  
- **Hilbert Curve** → Strong but slower  
- **Rectilinear** → Fast and simple  

---

🔗 Related:
- [[Infill Patterns]]
- [[Surface Quality Settings]]

---

## Summary (Quick Guide)

| Setting | Best For | Tradeoff |
|--------|--------|---------|
| Shell Layers ↑ | Strength & smooth top | Longer print time |
| Shell Thickness | Consistent strength | More material |
| Surface Density ↓ | Lightweight parts | Less strength |
| Overlap 25–30% | Strong bonding | Slight over-extrusion risk |
| Monotonic Line | Best surface finish | Slightly slower |

---