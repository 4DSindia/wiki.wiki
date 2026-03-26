# Other Settings: Special Mode

These settings control **advanced slicing behaviors**, including:
- Layer processing  
- Print order  
- Special effects (like vase mode)  

---

## Slicing Mode

**Variable:** `slicing_mode`

Determines how the model is sliced into layers.

---

### Regular
- Default mode  
- Standard layer-by-layer slicing  

✅ Use for most prints  

---

### Close Holes
- Automatically fills gaps in the model (XY plane)  

### Use Case:
- Broken / non-manifold STL files  
- Models with missing surfaces  

---

### Even-Odd
- Special slicing logic  

### Use Case:
- Specific models like:
  - 3DLabPrint airplane designs  

⚠️ Not for general use  

---

## Print Sequence

**Variable:** `print_sequence`

Controls how multiple objects are printed.

---

### By Layer
- Prints all objects layer-by-layer  

### Benefits:
- Faster  
- Less travel  

✅ Recommended for most cases  

---

### By Object
- Prints one object fully, then moves to next  

### Benefits:
- Better cooling  
- Multi-material per object  

### ⚠️ Requirements:
- Objects must be spaced apart  
- Risk of nozzle collision  

---

## Intra-layer Order

**Variable:** `print_order`

Controls order within a layer.

---

### Default
- Optimized movement (faster)  

---

### As Object List
- Follows object list order  

### Use Case:
- Debugging  
- Custom sequencing  

---

## Spiral Vase Mode 🏺

**Variable:** `spiral_mode`

- Converts model into **single-wall continuous spiral**  

### Features:
- No layer seams  
- Smooth surface  
- Continuous extrusion  

### Best For:
- Vases  
- Decorative prints  

---

## Smooth Spiral

**Variable:** `spiral_mode_smooth`

- Smooths X/Y movements  

### Result:
- Even cleaner surface  
- No visible artifacts  

---

## Max XY Smoothing

**Variable:** `spiral_mode_max_xy_smoothing`

- Max movement allowed for smoothing  

### Effects:
- Higher = smoother  
- Too high = shape distortion  

---

## Spiral Starting Flow Ratio

**Variable:** `spiral_starting_flow_ratio`

- Controls extrusion at start of spiral  

### Why:
- Prevents under-extrusion at transition  

---

## Spiral Finishing Flow Ratio

**Variable:** `spiral_finishing_flow_ratio`

- Controls extrusion at end  

### Why:
- Avoids weak ending layers  

---

## Timelapse

**Variable:** `timelapse_type`

- Controls timelapse generation  

⚠️ Work in Progress (WIP)

---

## Summary (Quick Guide)

| Setting | Best For | Tradeoff |
|--------|--------|---------|
| Regular | Normal prints | No special effects |
| Close Holes | Broken models | May alter geometry |
| By Layer | Speed | Less isolation |
| By Object | Multi-part quality | Slower |
| Spiral Vase | Decorative prints | Weak structure |
| Smooth Spiral | Premium finish | Slight distortion |

---

## Pro Tips 💡

- Use **By Object** for multi-material prints  
- Use **Close Holes** to fix bad STL files  
- Use **Spiral Vase** only for hollow designs  

---