Major Characters Start Data

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
     (10304): return "Mon Mothma";
     (10305): return "Leia Organa";
     (10306): return "Luke Skywalker";
     (10307): return "Han Solo";
     (10368): return "Emperor Palpatine";          
     (10369): return "Darth Vader";     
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
    u32 diplomacy_base;
    u32 diplomacy_variance;
    u32 espionage_base;
    u32 espionage_variance;
    u32 ship_design_base;
    u32 ship_design_variance;
    u32 troop_design_base;
    u32 troop_design_variance;
    u32 facility_design_base;
    u32 facility_desigh_variance;
    u32 combat_base;
    u32 combat_variance;
    u32 leadership_base;
    u32 leadeership_varianace;
    u32 loyalty_base;
    u32 loyalty_variance;
    u32 jedi_probability;
    u32 jedi;
    u32 jedi_level_base;
    u32 jedi_level_variance;
    u32 admiral;
    u32 commander;
    u32 general;
    u32 loyal;
    u32 jedi_teacher;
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
| `0x30000240` | 576  | 48   | Mon Mothma
| `0x31000241` | 577  | 49   | Leia Organa
| `0x32000242` | 578  | 50   | Luke Skywalker
| `0x33000243` | 579  | 51   | Han Solo
| `0x34000280` | 640  | 52   | Emperor Palpatine
| `0x35000281` | 641  | 53   | Darth Vader

### Contents
```yaml
---
header: 
    magic: 1
    entries: 6
    current_type: 48
    sibling_type: 56
list: 
    - 
        id: 576
        u32 @ 0x14: 1
        production: 0
        next_production: 0
        type: 48
        text_resid: 10304
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 100
            diplomacy_variance: 0
            espionage_base: 10
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 10
            combat_variance: 0
            leadership_base: 100
            leadeership_varianace: 0
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 0
            jedi: 0
            jedi_level_base: 0
            jedi_level_variance: 0
            admiral: 0
            commander: 0
            general: 0
            loyal: 1
            jedi_teacher: 0
    - 
        id: 577
        u32 @ 0xA8: 1
        production: 0
        next_production: 0
        type: 49
        text_resid: 10305
        text_dllid: 2
        table_contents @ 0xBC: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 120
            diplomacy_variance: 0
            espionage_base: 30
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 50
            combat_variance: 0
            leadership_base: 70
            leadeership_varianace: 0
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 100
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 0
            admiral: 0
            commander: 0
            general: 0
            loyal: 1
            jedi_teacher: 0
    - 
        id: 578
        u32 @ 0x13C: 1
        production: 0
        next_production: 0
        type: 50
        text_resid: 10306
        text_dllid: 2
        table_contents @ 0x150: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 50
            diplomacy_variance: 0
            espionage_base: 50
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 90
            combat_variance: 0
            leadership_base: 70
            leadeership_varianace: 0
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 100
            jedi: 1
            jedi_level_base: 50
            jedi_level_variance: 0
            admiral: 1
            commander: 1
            general: 1
            loyal: 1
            jedi_teacher: 1
    - 
        id: 579
        u32 @ 0x1D0: 1
        production: 0
        next_production: 0
        type: 51
        text_resid: 10307
        text_dllid: 2
        table_contents @ 0x1E4: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 10
            diplomacy_variance: 0
            espionage_base: 100
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 100
            combat_variance: 0
            leadership_base: 90
            leadeership_varianace: 0
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 0
            jedi: 0
            jedi_level_base: 0
            jedi_level_variance: 0
            admiral: 1
            commander: 1
            general: 1
            loyal: 1
            jedi_teacher: 0
    - 
        id: 640
        u32 @ 0x264: 1
        production: 0
        next_production: 0
        type: 52
        text_resid: 10368
        text_dllid: 2
        table_contents @ 0x278: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 30
            diplomacy_variance: 0
            espionage_base: 20
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 50
            combat_variance: 0
            leadership_base: 100
            leadeership_varianace: 0
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 100
            jedi: 1
            jedi_level_base: 150
            jedi_level_variance: 0
            admiral: 0
            commander: 0
            general: 0
            loyal: 1
            jedi_teacher: 0
    - 
        id: 641
        u32 @ 0x2F8: 1
        production: 0
        next_production: 0
        type: 53
        text_resid: 10369
        text_dllid: 2
        table_contents @ 0x30C: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 40
            diplomacy_variance: 0
            espionage_base: 50
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 100
            combat_variance: 0
            leadership_base: 100
            leadeership_varianace: 0
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 100
            jedi: 1
            jedi_level_base: 120
            jedi_level_variance: 0
            admiral: 1
            commander: 1
            general: 1
            loyal: 1
            jedi_teacher: 1
```