# Strength Settings: Sparse Infill Density

**Variable:** `sparse_infill_density`

Infill density determines how much material is used to fill the internal structure of a 3D print.  
It is expressed as a percentage:

- `0%` → Hollow  
- `100%` → Fully solid  

---

## Effects of Infill Density

### Increasing Density
- ✅ Improves **strength**  
- ✅ Increases **rigidity**  
- ❌ Uses more **material**  
- ❌ Increases **print time**  

---

## Important Notes

- Density is calculated as a percentage of the **infill volume**, not the total object volume  
- Different **infill patterns** interpret density differently  
- Actual material usage may vary depending on pattern type  

---

## Typical Density Guidelines

| Density | Use Case |
|--------|--------|
| 0–10% | Decorative / visual prints |
| 10–20% | Standard prints |
| 20–40% | Functional parts |
| 40–60% | Strong mechanical parts |
| 60–100% | Maximum strength / solid parts |

---

## Tips

- Use **lower density + more walls** for better strength-to-weight ratio  
- Combine with:
  - Higher **wall loops**  
  - More **top/bottom shells**  

---

🔗 Related:
- [[Infill Patterns]]
- [[Wall Settings]]
- [[Top and Bottom Shells]]
- [[Strength Optimization]]

---

## Summary

| Setting | Impact |
|--------|-------|
| Low Density | Fast, lightweight, weak |
| Medium Density | Balanced strength & speed |
| High Density | Strong but slow & heavy |

---