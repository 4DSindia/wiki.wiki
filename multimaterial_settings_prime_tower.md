# Multi-Material Settings: Prime Tower

The **Prime Tower (Wipe Tower)** is used in multi-material 3D printing to:

- Clean residual filament from the nozzle  
- Stabilize pressure inside the nozzle  
- Prevent color mixing and surface defects  

---

## Width

**Variable:** `prime_tower_width`

- Defines the width of the prime tower  
- Larger width → more stable but uses more material  

---

## Brim Width

**Variable:** `prime_tower_brim_width`

- Adds a brim around the tower  
- Improves:
  - Bed adhesion  
  - Stability  

---

## Wipe Tower Rotation Angle

**Variable:** `wipe_tower_rotation_angle`

- Rotates the tower relative to the X-axis  
- Useful for:
  - Avoiding collisions  
  - Better placement on build plate  

---

## Maximal Bridging Distance

**Variable:** `wipe_tower_bridging`

- Maximum unsupported distance in sparse layers  
- Affects tower strength and print reliability  

---

## Purge Line Spacing

**Variable:** `wipe_tower_extra_spacing`

- Controls spacing between purge lines  
- Wider spacing → less material  
- Narrow spacing → better cleaning  

---

## Extra Flow for Purge

**Variable:** `wipe_tower_extra_flow`

- Adjusts extrusion amount during purge  
- Higher flow → thicker purge lines  
- Helps improve nozzle cleaning  

---

## Maximum Print Speed

**Variable:** `wipe_tower_max_purge_speed`

Controls speed during:
- Purging  
- Printing sparse layers  

### Notes
- Limited by:
  - Filament max volumetric speed  
  - Sparse infill speed  

### ⚠️ Warning
- Too high speed can:
  - Reduce tower stability  
  - Cause nozzle collisions  

**Default:** ~90 mm/s  

---

## Wall Type

**Variable:** `wipe_tower_wall_type`

Defines the shape of the tower.

### Rectangle
- Default  
- Simple and stable  

---

### Cone
- Wider base for better stability  
- Includes bottom fillet  

---

### Rib
- Adds ribs for extra strength  
- Best for tall towers  

---

## Stabilization Cone Apex Angle

**Variable:** `wipe_tower_cone_angle`

- Controls cone sharpness  
- Larger angle → wider base → more stable  

---

## Extra Rib Length

**Variable:** `wipe_tower_extra_rib_length`

- Adjusts rib size  
- Positive → larger ribs  
- Negative → smaller ribs  

---

## Rib Width

**Variable:** `wipe_tower_rib_width`

- Thickness of rib walls  
- Wider ribs → stronger tower  

---

## Fillet Wall

**Variable:** `wipe_tower_fillet_wall`

- Adds rounded edges to tower  
- Improves:
  - Stability  
  - Print quality  

---

## No Sparse Layers

**Variable:** `wipe_tower_no_sparse_layers`

### Behavior
- Skips printing tower on layers without tool changes  
- On tool-change layers:
  - Nozzle moves down to print tower  

### ⚠️ Important
- User must ensure:
  - No collision with printed object  

---

🔗 Related:
- [[Multi Material Printing]]
- [[Support Settings]]
- [[Filament Settings]]

---

## Summary (Quick Guide)

| Setting | Best For | Tradeoff |
|--------|--------|---------|
| Wider Tower | Stability | More material |
| Brim | Adhesion | Extra space |
| Cone Wall | Stability | Slightly more time |
| Rib Structure | Tall towers | More complexity |
| High Purge Flow | Clean nozzle | More material |
| No Sparse Layers | Faster prints | Collision risk |

---