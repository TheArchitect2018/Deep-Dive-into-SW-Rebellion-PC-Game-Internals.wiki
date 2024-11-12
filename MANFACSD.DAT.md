Manufacturing Facilities Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

       1:40 Orbital Shipyard (8448)
       2:41 Training Facility (8449)
       3:42 Construction Yard (8450)
       4:40 Advanced Shipyard (8451)
       5:41 Advanced Training Facility (8452)
       6:42 Advanced Construction Yard (8453
fn get_text_name(u32 resid) {
   match (resid) {
     (8448): return "Orbital Shipyard";
     (8449): return "Training Facility";
     (8450): return "Construction Yar";
     (8451): return "Advanced Shipyard";      
     (8452): return "Advanced Training Facility";
     (8453): return "Advanced Construction Yard";                        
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
    u32 attack_strength;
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
| `0x22000001` | 1    | 34   | KDY-150
| `0x23000002` | 2    | 35   | LNR Series I
| `0x24000003` | 3    | 36   | GenCore Level I
| `0x25000004` | 4    | 37   | Death Star Shield
| `0x23000005` | 5    | 35   | LNR Series II
| `0x24000006` | 6    | 36   | GenCore Level II

### Contents
```yaml
---
header: 
    magic: 1
    entries: 6
    current_type: 34
    sibling_type: 40
list: 
    - 
        id: 1
        u32 @ 0x14: 1
        production: 42
        next_production: 43
        type: 34
        text_resid: 8704
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 1
            refined_material_cost: 4
            maintenance_cost: 4
            research_order: 0
            research_difficulty: 0
            bombardment_defense: 5
            attack_strength: 2000
            shield_strength: 0
    - 
        id: 2
        u32 @ 0x50: 1
        production: 42
        next_production: 43
        type: 35
        text_resid: 8705
        text_dllid: 2
        table_contents @ 0x64: 
            alliance: 1
            empire: 1
            refined_material_cost: 7
            maintenance_cost: 7
            research_order: 0
            research_difficulty: 0
            bombardment_defense: 4
            attack_strength: 800
            shield_strength: 0
    - 
        id: 3
        u32 @ 0x8C: 1
        production: 42
        next_production: 43
        type: 36
        text_resid: 8706
        text_dllid: 2
        table_contents @ 0xA0: 
            alliance: 1
            empire: 1
            refined_material_cost: 12
            maintenance_cost: 12
            research_order: 0
            research_difficulty: 0
            bombardment_defense: 2
            attack_strength: 0
            shield_strength: 40
    - 
        id: 4
        u32 @ 0xC8: 1
        production: 42
        next_production: 43
        type: 37
        text_resid: 8832
        text_dllid: 2
        table_contents @ 0xDC: 
            alliance: 0
            empire: 1
            refined_material_cost: 25
            maintenance_cost: 20
            research_order: 3
            research_difficulty: 24
            bombardment_defense: 1
            attack_strength: 0
            shield_strength: 0
    - 
        id: 5
        u32 @ 0x104: 1
        production: 42
        next_production: 43
        type: 35
        text_resid: 8707
        text_dllid: 2
        table_contents @ 0x118: 
            alliance: 1
            empire: 1
            refined_material_cost: 10
            maintenance_cost: 4
            research_order: 4
            research_difficulty: 40
            bombardment_defense: 3
            attack_strength: 5000
            shield_strength: 0
    - 
        id: 6
        u32 @ 0x140: 1
        production: 42
        next_production: 43
        type: 36
        text_resid: 8708
        text_dllid: 2
        table_contents @ 0x154: 
            alliance: 1
            empire: 1
            refined_material_cost: 20
            maintenance_cost: 7
            research_order: 6
            research_difficulty: 40
            bombardment_defense: 3
            attack_strength: 0
            shield_strength: 80
```
