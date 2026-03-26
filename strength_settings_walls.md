# Strength Settings: Walls

In 3D printing, **walls** refer to the outer layers of a printed object that provide its shape and structural integrity.  

Adjusting wall settings can significantly affect:
- Layer adhesion  
- Strength  
- Rigidity  
- Surface appearance  
- Print time  

---

## Wall Loops

**Variable:** `wall_loops`

Defines how many perimeters (loops) are printed around the object.

### Effects of Increasing Wall Loops
- ✅ Improves **strength and rigidity**  
- ✅ Enhances **layer adhesion**  
- ✅ Reduces **infill ghosting**  
- ❌ Increases **print time**  

### Typical Usage
- 2 walls → Standard prints  
- 3–4 walls → Functional / strong parts  
- 5+ walls → High-strength or load-bearing parts  

---

🔗 Related:
- [[Infill Settings]]
- [[Wall Thickness]]
- [[Strength Optimization]]

---

## Alternate Extra Wall

**Variable:** `alternate_extra_wall`

Adds an extra wall on every alternate layer.

### Benefits
- Improves **vertical strength**  
- Helps infill get wedged between walls  
- Stronger bonding between layers  

### Requirements
- Must disable: `Ensure Vertical Shell Thickness`

### ⚠️ Warning
Not recommended with:
- **Lightning Infill** (insufficient infill support)  
- **Ensure Vertical Shell Thickness: ALL**

---

🔗 Related:
- [[Infill Types]]
- [[Shell Thickness]]

---

## Detect Thin Wall

**Variable:** `detect_thin_wall`

Handles walls that are too thin for multiple perimeters.

### Behavior
- Default: walls printed as **closed loops**  
- Enabled: thin walls printed as **single extrusion lines**  

### Pros
- Can print **very fine details**  
- Prevents missing thin geometry  

### Cons
- Reduced **strength**  
- Lower **surface quality**  
- Not a closed loop → weaker structure  

---

### Tip
It is recommended to use **Arachne Wall Generator** instead.

- Automatically adjusts wall width  
- Produces better results for thin features  
- Disables this setting internally  

---

### Notes
- Good for **small details**  
- May create defects in **large prints** due to inconsistent thickness  

---

🔗 Related:
- [[Arachne Wall Generator]]
- [[Advanced Wall Settings]]

---

## Summary (Quick Guide)

| Setting | Best For | Tradeoff |
|--------|--------|---------|
| Wall Loops ↑ | Strength & durability | Longer print time |
| Alternate Extra Wall | Vertical strength | Compatibility limits |
| Detect Thin Wall | Small details | Weak thin walls |

---