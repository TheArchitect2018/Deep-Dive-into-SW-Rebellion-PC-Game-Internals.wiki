Troop Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
    (9280): return "Alliance Fleet Regiment";
    (9281): return "Alliance Army Regiment";
    (9282): return "Sullustan Regiment";
    (9283): return "Wookiee Regiment";
    (9284): return "Mon Calamari Regiment";
    (9344): return "Stormtrooper Regiment";
    (9345): return "Imperial Fleet Regiment";
    (9346): return "Imperial Army Regiment";
    (9347): return "War Droid Regiment";
    (9348): return "Dark Trooper Regiment";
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
    u32 uprising_defense;
    u32 detection;
    u32 bombardment_defense;
    u32 attack_strength;
    u32 defense_strength;       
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
| `0x10000001` | 1    | 16   | Alliance Fleet Regiment
| `0x10000002` | 2    | 16   | Alliance Army Regiment
| `0x10000003` | 3    | 16   | Sullustan Regiment
| `0x10000004` | 4    | 16   | Wookiee Regiment
| `0x10000005` | 5    | 16   | Mon Calamari Regiment
| `0x10000006` | 6    | 16   | Stormtrooper Regiment
| `0x10000007` | 7    | 16   | Imperial Fleet Regiment
| `0x10000008` | 8    | 16   | Imperial Army Regiment
| `0x10000009` | 9    | 16   | War Droid Regiment
| `0x1000000a` | 10   | 16   | Dark Trooper Regiment

### Contents
```yaml
---
header: 
    magic: 1
    entries: 10
    current_type: 16
    sibling_type: 20
list: 
    - 
        id: 1
        u32 @ 0x14: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9280
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 0
            refined_material_cost: 8
            maintenance_cost: 6
            research_order: 0
            research_difficulty: 0
            uprising_defense: 5
            detection: 15
            bombardment_defense: 5
            attack_strength: 6
            defense_strength: 3
    - 
        id: 2
        u32 @ 0x58: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9281
        text_dllid: 2
        table_contents @ 0x6C: 
            alliance: 1
            empire: 0
            refined_material_cost: 6
            maintenance_cost: 3
            research_order: 0
            research_difficulty: 0
            uprising_defense: 5
            detection: 10
            bombardment_defense: 5
            attack_strength: 3
            defense_strength: 5
    - 
        id: 3
        u32 @ 0x9C: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9282
        text_dllid: 2
        table_contents @ 0xB0: 
            alliance: 1
            empire: 0
            refined_material_cost: 3
            maintenance_cost: 1
            research_order: 1
            research_difficulty: 12
            uprising_defense: 3
            detection: 35
            bombardment_defense: 2
            attack_strength: 1
            defense_strength: 4
    - 
        id: 4
        u32 @ 0xE0: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9283
        text_dllid: 2
        table_contents @ 0xF4: 
            alliance: 1
            empire: 0
            refined_material_cost: 10
            maintenance_cost: 8
            research_order: 3
            research_difficulty: 60
            uprising_defense: 6
            detection: 20
            bombardment_defense: 4
            attack_strength: 8
            defense_strength: 4
    - 
        id: 5
        u32 @ 0x124: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9284
        text_dllid: 2
        table_contents @ 0x138: 
            alliance: 1
            empire: 0
            refined_material_cost: 6
            maintenance_cost: 4
            research_order: 2
            research_difficulty: 40
            uprising_defense: 5
            detection: 20
            bombardment_defense: 9
            attack_strength: 2
            defense_strength: 8
    - 
        id: 6
        u32 @ 0x168: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9344
        text_dllid: 2
        table_contents @ 0x17C: 
            alliance: 0
            empire: 1
            refined_material_cost: 9
            maintenance_cost: 6
            research_order: 0
            research_difficulty: 0
            uprising_defense: 6
            detection: 25
            bombardment_defense: 6
            attack_strength: 6
            defense_strength: 6
    - 
        id: 7
        u32 @ 0x1AC: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9345
        text_dllid: 2
        table_contents @ 0x1C0: 
            alliance: 0
            empire: 1
            refined_material_cost: 7
            maintenance_cost: 5
            research_order: 0
            research_difficulty: 0
            uprising_defense: 5
            detection: 20
            bombardment_defense: 2
            attack_strength: 5
            defense_strength: 3
    - 
        id: 8
        u32 @ 0x1F0: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9346
        text_dllid: 2
        table_contents @ 0x204: 
            alliance: 0
            empire: 1
            refined_material_cost: 6
            maintenance_cost: 3
            research_order: 0
            research_difficulty: 0
            uprising_defense: 5
            detection: 15
            bombardment_defense: 5
            attack_strength: 3
            defense_strength: 5
    - 
        id: 9
        u32 @ 0x234: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9347
        text_dllid: 2
        table_contents @ 0x248: 
            alliance: 0
            empire: 1
            refined_material_cost: 9
            maintenance_cost: 8
            research_order: 1
            research_difficulty: 46
            uprising_defense: 5
            detection: 5
            bombardment_defense: 2
            attack_strength: 8
            defense_strength: 2
    - 
        id: 10
        u32 @ 0x278: 1
        production: 41
        next_production: 42
        type: 16
        text_resid: 9348
        text_dllid: 2
        table_contents @ 0x28C: 
            alliance: 0
            empire: 1
            refined_material_cost: 12
            maintenance_cost: 8
            research_order: 2
            research_difficulty: 66
            uprising_defense: 8
            detection: 30
            bombardment_defense: 6
            attack_strength: 8
            defense_strength: 8
```
