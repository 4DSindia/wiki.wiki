# 🏠 Smartrix Slicer Wiki

Welcome to the **Smartrix Slicer Wiki** — a comprehensive guide to understanding and optimizing slicing parameters for high-performance 3D printing.

This documentation is designed for:
- 🖨️ Professional users running production printers  
- ⚙️ Advanced users optimizing performance and quality  
- 🏭 Print farms requiring consistency and scalability  

---

# 🚀 1. Profiles System (Core of Slicing)

Smartrix uses a **modular profile system**, separating configuration into three layers:

## 🔹 Printer Profile
Defines hardware capabilities:
- Build volume
- Nozzle diameter
- Motion system (Cartesian / CoreXY)
- Max speed & acceleration limits

**Impact:**  
Incorrect printer profile leads to:
- Mechanical stress
- Missed steps
- Print artifacts

---

## 🔹 Filament Profile
Defines material behavior:
- Nozzle temperature
- Bed temperature
- Cooling fan speed
- Flow ratio

**Impact:**  
Material-specific tuning is critical.  
Example:
- PLA → high cooling, lower temp  
- ABS → low cooling, high temp  

---

## 🔹 Process Profile
Controls how the model is printed:
- Layer height
- Speed
- Infill
- Supports

**Impact:**  
This is where most **quality vs speed trade-offs** are made.

---

# ⚙️ 2. Core Printing Parameters

---

# 🧱 2.1 Infill System

## 🔹 Sparse Infill Density

Controls internal structure strength and material usage.

- Low density reduces weight and time
- High density increases strength and rigidity

| Density | Application |
|--------|------------|
| 5–10%  | Visual models |
| 15–25% | Functional parts |
| 30–50% | Load-bearing parts |
| 60%+   | Structural components |

---

## 🔹 Infill Pattern

### Grid
- Fast and simple
- Suitable for general use

### Gyroid
- Continuous 3D structure
- Reduces vibration
- Ideal for high-speed printing

### Cubic
- Uniform strength in all directions
- Good for mechanical parts

**Advanced Insight:**  
Gyroid reduces sudden direction changes → less ringing in high-speed systems.

---

# 🟦 2.2 First Layer & Adhesion

The first layer determines **print success rate**.

---

## 🔹 First Layer Height

- Typical: `0.2 – 0.28 mm`
- Higher height improves adhesion
- Lower height improves dimensional accuracy

---

## 🔹 First Layer Speed

- Recommended: `15–30 mm/s`
- Slower speed ensures:
  - Better bed bonding
  - Reduced failure probability

---

## 🔹 Skirt

Used to prime the nozzle before printing.

- Does NOT improve adhesion
- Helps stabilize extrusion

**Recommended:**
- 2–3 lines
- Distance: 3–5 mm

---

## 🔹 Brim

Extends the base of the model to improve adhesion.

**Use Cases:**
- Small footprint models
- Warping materials (ABS, Nylon)

**Recommended:**
- 5–10 lines

---

## 🔹 Bed Type Considerations

| Bed Type | Characteristics |
|----------|----------------|
| PEI      | Excellent adhesion, easy removal |
| Glass    | Smooth finish, requires adhesive |
| Textured | Strong grip, slightly rough surface |

---

# 🧪 3. Special Modes

---

## 🔹 Vase Mode (Spiralize Outer Contour)

- Prints a continuous spiral wall
- Eliminates seams
- No top layers, no infill

**Applications:**
- Decorative objects
- Lightweight structures

---

## 🔹 Bridge Settings

Used when printing over gaps.

### Key Parameters:
- Bridge speed → lower is better
- Fan speed → increase cooling

**Goal:**  
Prevent sagging during unsupported extrusion.

---

## 🔹 Overhang Optimization

- < 45° → generally safe
- 45°–60° → requires cooling tuning
- > 60° → supports recommended

---

# 🎨 4. Multi-Material Printing

---

## 🔹 Flush Mechanism

Required to clean nozzle when switching materials.

### Methods:

### Flush into Infill
- Reduces waste
- Slight risk of contamination

### Flush into Object
- Better color transition
- May affect internal quality

### Flush Tower
- Dedicated purge structure
- Highest reliability

---

## 🔹 Flush Volume Optimization

- Too low → color contamination
- Too high → material waste

**Best Practice:**  
Tune per material combination.

---

# 🧰 5. Calibration System

Calibration is essential for **precision and repeatability**.

---

## 🔹 Flow Ratio Calibration

Adjusts extrusion multiplier.

### Issues:
- Over-extrusion → blobs, poor surface
- Under-extrusion → gaps, weak layers

---

## 🔹 Cornering Calibration

Controls speed at direction changes.

### Benefits:
- Reduces ringing
- Improves edge sharpness

---

## 🔹 Input Shaping

Reduces vibration artifacts.

### Required for:
- High-speed printers
- CoreXY systems

---

## 🔹 Pressure Advance (Adaptive)

Compensates for extrusion delay during acceleration.

### Benefits:
- Cleaner corners
- Consistent extrusion
- Reduced blobs

---

# ⚡ 6. Performance Optimization

---

## 🔹 Speed Distribution Strategy

| Feature        | Recommended Speed |
|----------------|------------------|
| Outer Wall     | Slow             |
| Inner Wall     | Medium           |
| Infill         | Fast             |

---

## 🔹 Acceleration Control

- Higher acceleration = faster prints
- Excessive acceleration causes:
  - Ringing
  - Mechanical stress

---

## 🔹 Cooling Strategy

| Material | Cooling |
|----------|--------|
| PLA      | High   |
| PETG     | Medium |
| ABS      | Low    |

---

# 📌 7. Real-World Best Practices

- Always validate first layer before full print  
- Maintain separate profiles per material  
- Avoid extreme speeds without calibration  
- Use gyroid infill for high-speed stability  
- Monitor environmental conditions (temperature, airflow)  

---

# 🛠️ Future Enhancements (Smartrix Vision)

- Smart auto-calibration engine  
- AI-based print failure detection  
- Dynamic profile optimization  
- Multi-printer synchronization  

---

# 📄 Footer

**Smartrix Slicer Wiki**  
Built for high-performance 3D printing 🚀  
Maintained by 4DS India  