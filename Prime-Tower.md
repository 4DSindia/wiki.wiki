# 🏗️ Prime Tower (Purge Tower)

The **Prime Tower** (also known as a purge tower) is a structure printed alongside your model during **multi-material or multi-color printing**. Its purpose is to **clean (flush) the nozzle** when switching between filaments, ensuring accurate color transitions and preventing material contamination.

---

# 🎯 Purpose of Prime Tower

During filament switching:
- Old material remains inside the nozzle
- New material mixes with previous color/material

The Prime Tower solves this by:
- Extruding leftover filament into a separate structure
- Stabilizing flow before printing the actual model

---

# ⚙️ How It Works

1. Printer switches filament (Tool change)
2. Nozzle moves to Prime Tower
3. Extrudes required purge volume
4. Clean filament flow is restored
5. Printing resumes on model

---

# 📌 When to Use Prime Tower

Use Prime Tower when:

- 🎨 Multi-color printing (AMS/MMU systems)
- 🧪 Multi-material prints (PLA + PETG, etc.)
- 🔄 Frequent tool changes
- 🎯 High-quality surface requirements

---

# ⚠️ When NOT Required

Prime Tower may be unnecessary when:
- Single material printing
- Very low number of color changes
- Using "flush into infill/object" effectively

---

# ⚙️ Key Parameters

---

## 🔹 Prime Tower Size

Defines the footprint of the tower.

- Larger tower → better purge reliability
- Smaller tower → saves material but risk of contamination

**Recommended:**
- Start medium, increase if color mixing occurs

---

## 🔹 Prime Tower Position

- Should not interfere with model
- Prefer corner placement of build plate

---

## 🔹 Prime Tower Volume (Critical)

Controls how much filament is purged during tool change.

### Too Low:
- Color bleeding
- Material contamination

### Too High:
- Wasted filament
- Increased print time

**Best Practice:**
- Tune per material combination

---

## 🔹 Minimum Layer Time

Ensures tower layers cool properly.

- Important for small towers
- Prevents deformation

---

## 🔹 Extrusion Speed on Tower

- Slightly higher speeds can reduce time
- Too high → poor adhesion on tower

---

# 🎨 Prime Tower vs Flush Options

| Method | Material Waste | Print Quality | Reliability |
|--------|--------------|--------------|-------------|
| Prime Tower | High | Excellent | Very High |
| Flush into Infill | Low | Medium | Medium |
| Flush into Object | Medium | High | Medium |
| No Flush | None | Poor | Very Low |

---

# 🧠 Advanced Optimization

---

## 🔹 Reduce Material Waste

- Lower purge volume gradually
- Combine with "flush into infill"
- Optimize filament transition settings

---

## 🔹 Improve Color Accuracy

- Increase purge volume for:
  - Dark → Light transitions
  - Flexible → Rigid materials

---

## 🔹 High-Speed Printing Considerations

- Ensure tower adhesion is strong
- Avoid very thin towers (can wobble)
- Match acceleration with model settings

---

## 🔹 Multi-Material Challenges

Different materials require different purge lengths:

| Transition | Purge Requirement |
|-----------|------------------|
| PLA → PLA | Low |
| PLA → PETG | Medium |
| PETG → PLA | High |
| ABS → PLA | Very High |

---

# ⚠️ Common Issues & Fixes

---

## ❌ Color Mixing / Dirty Prints
**Cause:** Low purge volume  
**Fix:** Increase prime tower purge amount  

---

## ❌ Excess Material Waste
**Cause:** High purge volume  
**Fix:** Reduce volume + use infill flushing  

---

## ❌ Tower Collapse / Weak Structure
**Cause:** Small base or high speed  
**Fix:** Increase tower size and slow speed  

---

## ❌ Stringing Between Tower and Model
**Cause:** Poor retraction tuning  
**Fix:** Optimize retraction settings  

---

# 📊 Best Practices

- Always use Prime Tower for critical multi-color prints  
- Tune purge volume per filament pair  
- Monitor first few layer switches carefully  
- Combine with smart flushing strategies  
- Avoid over-optimization (quality > small material savings)  

---

# 🚀 Smartrix Optimization Strategy

For best results in Smartrix:

- Use **adaptive purge control (future feature)**  
- Combine **Prime Tower + Infill Flush hybrid mode**  
- Apply **AI-based purge tuning (planned)**  

---

# 📄 Summary

Prime Tower is essential for:
- Clean material transitions  
- Accurate color output  
- Reliable multi-material printing  

While it increases material usage, it provides the **highest reliability and print quality**, making it a critical feature in advanced slicing workflows.

---