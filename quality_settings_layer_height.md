# quality_settings_layer_height

## Layer Height

Layer height defines the vertical thickness of each printed layer. It is one of the most important parameters affecting both **print quality** and **printing speed**.

> 💡 **Tip**  
> Smartrix supports **Variable Layer Height**, allowing dynamic adjustment of layer thickness for better detail and efficiency.

---

## Effects of Layer Height

### Smaller Layer Heights

- ✅ Smoother surface finish  
- ✅ Less visible layer lines  
- ✅ Better detail on curves and fine features  
- ✅ Improved overhang performance  

### Larger Layer Heights

- ⚡ Faster print times  
- ⚡ Potentially stronger layer bonding  
- ❌ Reduced surface quality  
- ❌ More visible layer lines  

---

## Recommended Layer Height Ranges

| Nozzle Size | Min Layer Height | Max Layer Height | First Layer Height |
|------------|----------------|----------------|-------------------|
| 0.2 mm     | 0.04 mm        | 0.16 mm        | 0.12 mm           |
| 0.3 mm     | 0.06 mm        | 0.24 mm        | 0.18 mm           |
| 0.4 mm     | 0.08 mm        | 0.32 mm        | 0.25 mm           |
| 0.5 mm     | 0.10 mm        | 0.40 mm        | 0.30 mm           |
| 0.6 mm     | 0.12 mm        | 0.48 mm        | 0.35 mm           |
| 0.8 mm     | 0.16 mm        | 0.64 mm        | 0.45 mm           |
| 1.0 mm     | 0.20 mm        | 0.80 mm        | 0.55 mm           |

---

## General Guidelines

- 🟢 Ideal range: **20% – 80% of nozzle diameter**
- 🔴 Below 20%:
  - Risk of inconsistent extrusion  
  - "Fish scale" surface artifacts  
- 🔴 Above 80%:
  - Poor layer adhesion  
  - Reduced print accuracy  

---

## First Layer Height

Controls the thickness of the initial layer and is critical for **bed adhesion**.

- ✅ Recommended:  
  **0.25 mm for a 0.4 mm nozzle** (~62.5%)
- ⚠️ Maximum:  
  **65% of nozzle diameter**

### Benefits

- Better adhesion to the build plate  
- Compensates for surface imperfections  
- Improves first-layer success rate  

---

## Impact on Overhangs

Layer height directly affects overhang capability:

### Smaller Layer Height

- Better support between layers  
- Enables steeper overhangs  
- Reduces sagging  

### Larger Layer Height

- Larger unsupported gaps  
- Increased sagging  
- Requires supports earlier  

---

## Best Practices (Smartrix Defaults)

| Use Case            | Recommended Layer Height |
|--------------------|------------------------|
| High Detail Prints | 0.08 – 0.12 mm         |
| Standard Prints    | 0.16 – 0.20 mm         |
| Fast Prints        | 0.24 – 0.32 mm         |

---

## Related Features

- Variable Layer Height
- First Layer Settings
- Support Settings