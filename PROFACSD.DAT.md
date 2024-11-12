Production Facilities Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
     (8193): return "Mine";
     (8194): return "Refinery";
   }
};

fn make_id(u32 id, u32 type) {
   return (type << 24) | id;
};

fn descriptor(table_entry entry) {
   u32 value = make_id(entry.id, entry.type);
   return std::format("0x{:08x} id: {:d} type: {:d} ({:s})", value, entry.id, entry.type, get_text_name(entry.text_resid));
};

struct table_header {
    u32 magic;
    u32 entries;
    u32 current_type;
    u32 sibling_type;
};

struct table_contents {
    u32 alliance;
    u32 empire;
    u32 refined_material_cost;
    u32 maintenance_cost;  
    u32 research_order;
    u32 research_difficulty; 
    u32 bombardment_defense;  
    u32 processing_rate;       
};

struct table_entry {
    u32 id;
    u32;
    u32 production;
    u32 next_production;
    u32 type;
    u16 text_resid;
    u16 text_dllid;
    table_contents;
} [[format("descriptor")]];

table_header header @ 0x00;
table_entry list[header.entries] @ (0x00 + sizeof(header));
```

### Summary
| Unique-ID    | Id   | Type | Description
|--------------|------|------|--------------------- 
| `0x2c000001` | 1    | 44   | Mine
| `0x2d000002` | 2    | 45   | Refinery

### Contents
```yaml
---
header: 
    magic: 1
    entries: 2
    current_type: 44
    sibling_type: 48
list: 
    - 
        id: 1
        u32 @ 0x14: 1
        production: 42
        next_production: 43
        type: 44
        text_resid: 8193
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 1
            refined_material_cost: 20
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            bombardment_defense: 5
            processing_rate: 5
    - 
        id: 2
        u32 @ 0x4C: 1
        production: 42
        next_production: 43
        type: 45
        text_resid: 8194
        text_dllid: 2
        table_contents @ 0x60: 
            alliance: 1
            empire: 1
            refined_material_cost: 20
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            bombardment_defense: 2
            processing_rate: 5
```
