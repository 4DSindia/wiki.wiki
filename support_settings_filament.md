# Support Settings: Filament

Support filament settings allow you to customize which materials are used for different parts of support structures.

This is especially useful for:
- Multi-material printing  
- Easy support removal  
- Improved surface finish  

---

## Support Base Filament

**Variable:** `support_filament`

Defines the filament used for:
- Support base  
- Raft  

### Options
- `Default` → Uses the same filament as the model  
- Custom filament → Use a different material  

### Use Cases
- Same material → Simpler printing  
- Different material → Better removal or strength  

---

🔗 Related:
- [[Support Settings]]
- [[Filament Settings]]

---

## Support Interface Filament

**Variable:** `support_interface_filament`

Defines the filament used for the **interface layer** between:
- Support  
- Printed object  

### Options
- `Default` → Uses current filament  
- Custom filament → Use specialized material  

### Benefits of Custom Interface Filament
- Easier support removal  
- Better surface finish  
- Reduced scarring  

### Common Materials
- **PLA interface on PETG**  
- **PVA (water-soluble)** for clean removal  

---

🔗 Related:
- [[Support Interface]]
- [[Multi Material Printing]]

---

## Avoid Interface Filament for Base

**Variable:** `support_interface_not_for_body`

### Behavior
- Prevents using interface filament for:
  - Support base  
  - Structural support  

### Purpose
- Saves expensive interface material  
- Keeps strong base using normal filament  

---

## Summary (Quick Guide)

| Setting | Purpose | Benefit |
|--------|--------|--------|
| Support Filament | Base material | Strength & compatibility |
| Interface Filament | Contact layer | Easy removal & finish |
| Avoid Interface for Base | Material control | Cost saving |

---

🔗 Related:
- [[Support Removal]]
- [[Advanced Support Settings]]

---