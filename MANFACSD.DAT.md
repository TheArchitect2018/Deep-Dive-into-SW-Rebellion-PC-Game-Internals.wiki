Manufacturing Facilities Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
     (8448): return "Orbital Shipyard";
     (8449): return "Training Facility";
     (8450): return "Construction Yard";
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
| `0x28000001` | 1    | 40   | Orbital Shipyard
| `0x29000002` | 2    | 41   | Training Facility
| `0x2a000003` | 3    | 42   | Construction Yard
| `0x28000004` | 4    | 40   | Advanced Shipyard
| `0x29000005` | 5    | 41   | Advanced Training Facility
| `0x2a000006` | 6    | 42   | Advanced Construction Yard

### Contents
```yaml
---
header: 
    magic: 1
    entries: 6
    current_type: 40
    sibling_type: 44
list: 
    - 
        id: 1
        u32 @ 0x14: 1
        production: 42
        next_production: 43
        type: 40
        text_resid: 8448
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 1
            refined_material_cost: 20
            maintenance_cost: 13
            research_order: 0
            research_difficulty: 0
            bombardment_defense: 2
            attack_strength: 4
    - 
        id: 2
        u32 @ 0x4C: 1
        production: 42
        next_production: 43
        type: 41
        text_resid: 8449
        text_dllid: 2
        table_contents @ 0x60: 
            alliance: 1
            empire: 1
            refined_material_cost: 10
            maintenance_cost: 10
            research_order: 0
            research_difficulty: 0
            bombardment_defense: 3
            attack_strength: 4
    - 
        id: 3
        u32 @ 0x84: 1
        production: 42
        next_production: 43
        type: 42
        text_resid: 8450
        text_dllid: 2
        table_contents @ 0x98: 
            alliance: 1
            empire: 1
            refined_material_cost: 10
            maintenance_cost: 10
            research_order: 0
            research_difficulty: 0
            bombardment_defense: 3
            attack_strength: 4
    - 
        id: 4
        u32 @ 0xBC: 1
        production: 42
        next_production: 43
        type: 40
        text_resid: 8451
        text_dllid: 2
        table_contents @ 0xD0: 
            alliance: 1
            empire: 1
            refined_material_cost: 20
            maintenance_cost: 20
            research_order: 5
            research_difficulty: 60
            bombardment_defense: 2
            attack_strength: 2
    - 
        id: 5
        u32 @ 0xF4: 1
        production: 42
        next_production: 43
        type: 41
        text_resid: 8452
        text_dllid: 2
        table_contents @ 0x108: 
            alliance: 1
            empire: 1
            refined_material_cost: 10
            maintenance_cost: 10
            research_order: 1
            research_difficulty: 24
            bombardment_defense: 4
            attack_strength: 2
    - 
        id: 6
        u32 @ 0x12C: 1
        production: 42
        next_production: 43
        type: 42
        text_resid: 8453
        text_dllid: 2
        table_contents @ 0x140: 
            alliance: 1
            empire: 1
            refined_material_cost: 10
            maintenance_cost: 10
            research_order: 2
            research_difficulty: 40
            bombardment_defense: 4
            attack_strength: 2
```
