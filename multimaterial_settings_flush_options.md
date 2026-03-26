# Multi-Material Settings: Flush Options

Flush options control how excess filament is purged during **tool (filament) changes**.

These settings help:
- Reduce material waste  
- Improve print efficiency  
- Optimize multi-material printing  

---

## Flush into Objects' Infill

**Variable:** `flush_into_infill`

- Purges filament inside the **infill of the object**  
- Reduces need for purge on the prime tower  

### Benefits
- Less material waste  
- Faster printing  
- Reduced prime tower usage  

### ⚠️ Warning
- If outer walls are **transparent or light-colored**,  
  mixed infill colors may become visible  

### Requirement
- Works only when **Prime Tower is enabled**

---

🔗 Related:
- [[Prime Tower]]
- [[Infill Settings]]

---

## Flush into Objects' Support

**Variable:** `flush_into_support`

- Purges filament inside **support structures**  
- Uses support as a waste area  

### Benefits
- Saves material  
- Reduces purge tower usage  
- Efficient for support-heavy prints  

### Notes
- No visual impact (supports are removed)  

### Requirement
- Works only when **Prime Tower is enabled**

---

🔗 Related:
- [[Support Settings]]
- [[Prime Tower]]

---

## Summary (Quick Guide)

| Setting | Best For | Tradeoff |
|--------|--------|---------|
| Flush into Infill | Save material | Possible color bleed |
| Flush into Support | Efficient purge | Requires supports |

---

## Tips

- Use **Flush into Support** for safest results  
- Use **Flush into Infill** only when:
  - Walls are thick  
  - Material is not transparent  

---