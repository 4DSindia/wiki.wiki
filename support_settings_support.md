# Support Settings

Support structures are used in 3D printing to provide stability for **overhangs** and **complex geometries**.

They prevent sagging, improve print success, and enable printing of difficult shapes.

---

## Support Type

**Variable:** `support_type`

Defines how supports are generated.

### Normal
- Standard grid-based supports  
- Strong and reliable  
- Uses more material  

---

### Tree
- Branch-like supports  
- Saves material  
- Easier to remove  
- Best for organic shapes  

---

### Support Critical Regions Only

**Variable:** `support_critical_regions_only`

- Generates supports only for:
  - Sharp edges  
  - Cantilevers  
  - Critical overhangs  

- Reduces material usage  

---

### Auto
- Automatically generates supports where needed  
- Based on:
  - Geometry  
  - Overhang angles  

---

### Manual
- User-defined support placement  
- Full control over support areas  

---

🔗 Related:
- [[Overhang Settings]]
- [[Support Painting]]

---

## Support Style

**Variable:** `support_style`

Defines the structure and shape of supports.

### Grid
- Default for normal supports  
- Strong and stable  

---

### Snug
- Closer to model surface  
- Saves material  
- Reduces surface damage  

---

### Organic
- Default for tree supports  
- Smooth branching  
- Efficient material usage  

---

### Tree Slim
- Thin branches  
- Minimal material usage  
- Best for light supports  

---

### Tree Strong
- Thick branches  
- Stronger support  
- For heavy overhangs  

---

### Tree Hybrid
- Combines:
  - Tree supports  
  - Normal supports (under flat areas)  

---

🔗 Related:
- [[Support Optimization]]

---

## Threshold Angle

**Variable:** `support_threshold_angle`

- Defines when supports are generated  
- Based on overhang angle  

### Behavior
- Lower angle → more supports  
- Higher angle → fewer supports  

---

## Threshold Overlap

**Variable:** `support_threshold_overlap`

Used when `threshold_angle = 0`.

- Controls support based on **overlap distance**  
- Lower value → steeper overhangs without support  

---

## Initial Layer Density

**Variable:** `raft_first_layer_density`

- Density of first support/raft layer  
- Higher value → better adhesion  

---

## Initial Layer Expansion

**Variable:** `raft_first_layer_expansion`

- Expands first support layer  
- Improves:
  - Bed adhesion  
  - Stability  

---

## On Build Plate Only

**Variable:** `support_on_build_plate_only`

- Generates supports only from build plate  
- Avoids supports touching model surfaces  

### Use Case
- Cleaner surfaces  
- Easier post-processing  

---

## Ignore Small Overhangs

**Variable:** `support_remove_small_overhang`

- Skips tiny overhangs  
- Reduces unnecessary supports  

### Benefit
- Faster prints  
- Less material usage  

---

🔗 Related:
- [[Support Removal]]
- [[Print Cleanup]]

---

## Summary (Quick Guide)

| Setting | Best For | Tradeoff |
|--------|--------|---------|
| Normal Support | Strong support | More material |
| Tree Support | Easy removal | Slightly less stable |
| Snug Style | Clean surfaces | Slightly weaker |
| Low Threshold Angle | Safe prints | More supports |
| Build Plate Only | Clean model | Less coverage |
| Ignore Small Overhangs | Faster prints | Risk on tiny features |

---