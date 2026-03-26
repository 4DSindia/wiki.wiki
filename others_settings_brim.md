# Other Settings: Brim

A **brim** is a flat layer printed around the base of a model to improve **bed adhesion**.

It is especially useful for:
- Small contact area models  
- Warping-prone materials (ABS, Nylon, etc.)  
- Tall & thin prints  

---

## Type

**Variable:** `brim_type`

Controls how the brim is applied.

---

### Auto
- Automatically calculates optimal brim width  

### Based On:
- Model geometry (height vs base area)  
- Printing speed  
- Material type  
- Thermal behavior  

### Notes:
- Max width: **20 mm**  
- May disable itself if not needed  

---

### Painted
- Brim only where manually painted  

### Use Case:
- Precise control  
- Avoid unnecessary brim  

---

### Outer
- Brim around outer edges  

### Pros:
- Easy to remove  
- Most commonly used  

### Cons:
- May leave marks  

---

### Inner
- Brim inside holes/internal areas  

### Pros:
- Hidden seam  

### Cons:
- Hard to remove  
- Less effective  

---

### Outer and Inner
- Combines both  

### ⚠️ Tradeoff:
- Strong adhesion  
- Harder cleanup  

---

### Mouse Ears 🐭
- Small brim patches at corners  

### Benefits:
- Saves material  
- Targets warping areas  

---

## Ear Max Angle

**Variable:** `brim_ears_max_angle`

- Controls where mouse ears appear  

### Values:
- `0°` → Disabled  
- `<180°` → Only sharp corners  
- `180°` → Almost everywhere  

---

## Ear Detection Radius

**Variable:** `brim_ears_detection_length`

- Minimum feature size for detection  

### Notes:
- `0` → Disabled  
- Larger = fewer ears  

---

## Width

**Variable:** `brim_width`

- Total width of brim  

### Effects:
- Larger width → Better adhesion  
- More material & time  

---

## Brim-Object Gap

**Variable:** `brim_object_gap`

- Distance between brim and model  

### Effects:
- Small gap → Strong adhesion  
- Large gap → Easier removal  

### ⚠️ Warning:
Too large = brim useless  

---

## Brim Use EFC Outline

**Variable:** `brim_use_efc_outline`

- Aligns brim with **Elephant Foot Compensation (EFC)**  

### Use Case:
- When first layer is heavily modified  

### ⚠️ Warning:
- May fuse brim with model  
- Not needed for most setups  

---

## Tip 💡

- Use **Outer brim** for general prints  
- Use **Mouse ears** for sharp corners  
- Use **Auto** for beginners  

---

## Summary (Quick Guide)

| Setting | Best For | Tradeoff |
|--------|--------|---------|
| Outer | General use | Slight marks |
| Inner | Hidden areas | Hard removal |
| Auto | Easy setup | Less control |
| Mouse Ears | Corners only | Limited coverage |
| Wide Brim | Warping issues | More filament |

---