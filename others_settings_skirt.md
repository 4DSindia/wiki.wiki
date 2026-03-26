# Other Settings: Skirt

A **skirt** is one or more lines printed around the model on the first layer(s).

It is used to:
- Prime the nozzle  
- Stabilize extrusion  
- Check bed leveling  
- Act as a light draft shield (if tall)  

---

## Loops

**Variable:** `skirt_loops`

- Number of skirt lines printed  

### Recommendations
- `2 loops` → Standard  
- More loops → Better priming & buffer  
- `0` → Disable skirt  

---

## Type

**Variable:** `skirt_type`

### Combined
- One skirt around all objects  
- ✅ Recommended for general use  

---

### Per Object
- Each object gets its own skirt  
- Useful for:
  - Sequential printing (object-by-object)  

---

## Minimum Extrusion Length

**Variable:** `min_skirt_length`

- Minimum filament length to extrude  

### Behavior
- `0` → Disabled  
- Ensures proper priming even with few loops  

### Tip
Increase loops if needed (this setting ignores loop count during placement)

---

## Distance

**Variable:** `skirt_distance`

- Distance between skirt and object  

### Effects
- Larger distance → avoids collision  
- Smaller distance → saves space  

---

## Start Point

**Variable:** `skirt_start_angle`

- Defines where skirt starts (angle from center)  

### Notes
- `0°` = right side (+X axis)  
- Increases counter-clockwise  

---

## Speed

**Variable:** `skirt_speed`

- Print speed of skirt  

### Behavior
- `0` → Uses first layer speed  

### Recommendations
- Slower = better adhesion & priming  
- Too fast = skirt may detach  

---

## Height

**Variable:** `skirt_height`

- Number of layers skirt is printed  

### Typical Values
- `1 layer` → Standard priming  
- Multiple layers → Draft shield effect  

---

## Shield (Draft Shield)

**Variable:** `draft_shield`

- Converts skirt into a **draft shield**  

### Benefits
- Protects print from:
  - Air drafts  
  - Temperature fluctuations  

### Best For
- ABS  
- ASA  
- Open-frame printers  

### Modes
- Match tallest object  
- Fixed height (from skirt height)  

### ⚠️ Note
Increase `skirt_distance` if it intersects with:
- Brims  
- Supports  

---

## Single Loop After First Layer

**Variable:** `single_loop_draft_shield`

- Uses only **1 loop after first layer**  

### Benefits
- Saves material  
- Faster printing  

### Tradeoff
- Less strong shield  
- May warp or crack  

---

## Summary (Quick Guide)

| Setting | Best For | Tradeoff |
|--------|--------|---------|
| 2 Loops | Standard prints | Minimal extra material |
| More Loops | Better priming | More time & filament |
| Combined Type | Multi-object prints | Less control |
| Per Object | Sequential prints | More movement |
| Draft Shield | ABS/ASA prints | More material |
| Single Loop Shield | Faster prints | Less stability |

---