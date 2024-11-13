Special Forces Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
    (9536): return "Guerrillas";
    (9537): return "Infiltrators";
    (9538): return "Longprobe Y-wing Recon Team";
    (9539): return "Bothan Spies";
    (9600): return "Imperial Probe Droid";
    (9601): return "Imperial Espionage Droid";
    (9602): return "Imperial Commandos";
    (9603): return "Noghri Death Commandos";
    (9604): return "Bounty Hunters";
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
    u32 troop_training_base;
    u32 troop_training_variance;  
    u32 facility_design_base;
    u32 facility_design_variance;
    u32 combat_base;
    u32 combat_variance; 
    u32 leadership_base;
    u32 leadership_variance;
    u32 loyalty_base;    
    u32 loyalty_variance;     
    u32 mission_id;         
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
| `0x3c000001` | 1    | 60   | Guerrillas
| `0x3c000002` | 2    | 60   | Infiltrators
| `0x3c000003` | 3    | 60   | Longprobe Y-wing Recon Team
| `0x3c000004` | 4    | 60   | Bothan Spies
| `0x3c000005` | 5    | 60   | Imperial Probe Droid
| `0x3c000006` | 6    | 60   | Imperial Espionage Droid
| `0x3c000007` | 7    | 60   | Imperial Commandos
| `0x3c000008` | 8    | 60   | Noghri Death Commandos
| `0x3c000009` | 9    | 60   | Bounty Hunters

### Contents
```yaml
---
header: 
    magic: 1
    entries: 9
    current_type: 60
    sibling_type: 64
list: 
    - 
        id: 1
        u32 @ 0x14: 1
        production: 41
        next_production: 42
        type: 60
        text_resid: 9536
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 0
            refined_material_cost: 1
            maintenance_cost: 1
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 0
            espionage_base: 55
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_training_base: 0
            troop_training_variance: 0
            facility_design_base: 0
            facility_design_variance: 0
            combat_base: 20
            combat_variance: 0
            leadership_base: 50
            leadership_variance: 0
            loyalty_base: 100
            loyalty_variance: 0
            mission_id: 1
    - 
        id: 2
        u32 @ 0x88: 1
        production: 41
        next_production: 42
        type: 60
        text_resid: 9537
        text_dllid: 2
        table_contents @ 0x9C: 
            alliance: 1
            empire: 0
            refined_material_cost: 2
            maintenance_cost: 1
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 0
            espionage_base: 60
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_training_base: 0
            troop_training_variance: 0
            facility_design_base: 0
            facility_design_variance: 0
            combat_base: 55
            combat_variance: 0
            leadership_base: 0
            leadership_variance: 0
            loyalty_base: 100
            loyalty_variance: 0
            mission_id: 2
    - 
        id: 3
        u32 @ 0xFC: 1
        production: 41
        next_production: 42
        type: 60
        text_resid: 9538
        text_dllid: 2
        table_contents @ 0x110: 
            alliance: 1
            empire: 0
            refined_material_cost: 2
            maintenance_cost: 1
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 0
            espionage_base: 40
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_training_base: 0
            troop_training_variance: 0
            facility_design_base: 0
            facility_design_variance: 0
            combat_base: 30
            combat_variance: 0
            leadership_base: 0
            leadership_variance: 0
            loyalty_base: 100
            loyalty_variance: 0
            mission_id: 4
    - 
        id: 4
        u32 @ 0x170: 1
        production: 41
        next_production: 42
        type: 60
        text_resid: 9539
        text_dllid: 2
        table_contents @ 0x184: 
            alliance: 1
            empire: 0
            refined_material_cost: 1
            maintenance_cost: 1
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 0
            espionage_base: 70
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_training_base: 0
            troop_training_variance: 0
            facility_design_base: 0
            facility_design_variance: 0
            combat_base: 0
            combat_variance: 0
            leadership_base: 0
            leadership_variance: 0
            loyalty_base: 100
            loyalty_variance: 0
            mission_id: 8
    - 
        id: 5
        u32 @ 0x1E4: 1
        production: 41
        next_production: 42
        type: 60
        text_resid: 9600
        text_dllid: 2
        table_contents @ 0x1F8: 
            alliance: 0
            empire: 1
            refined_material_cost: 1
            maintenance_cost: 1
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 0
            espionage_base: 30
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_training_base: 0
            troop_training_variance: 0
            facility_design_base: 0
            facility_design_variance: 0
            combat_base: 10
            combat_variance: 0
            leadership_base: 0
            leadership_variance: 0
            loyalty_base: 100
            loyalty_variance: 0
            mission_id: 256
    - 
        id: 6
        u32 @ 0x258: 1
        production: 41
        next_production: 42
        type: 60
        text_resid: 9601
        text_dllid: 2
        table_contents @ 0x26C: 
            alliance: 0
            empire: 1
            refined_material_cost: 1
            maintenance_cost: 1
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 0
            espionage_base: 60
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_training_base: 0
            troop_training_variance: 0
            facility_design_base: 0
            facility_design_variance: 0
            combat_base: 5
            combat_variance: 0
            leadership_base: 0
            leadership_variance: 0
            loyalty_base: 100
            loyalty_variance: 0
            mission_id: 512
    - 
        id: 7
        u32 @ 0x2CC: 1
        production: 41
        next_production: 42
        type: 60
        text_resid: 9602
        text_dllid: 2
        table_contents @ 0x2E0: 
            alliance: 0
            empire: 1
            refined_material_cost: 2
            maintenance_cost: 1
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 0
            espionage_base: 55
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_training_base: 0
            troop_training_variance: 0
            facility_design_base: 0
            facility_design_variance: 0
            combat_base: 55
            combat_variance: 0
            leadership_base: 50
            leadership_variance: 0
            loyalty_base: 100
            loyalty_variance: 0
            mission_id: 1024
    - 
        id: 8
        u32 @ 0x340: 1
        production: 41
        next_production: 42
        type: 60
        text_resid: 9603
        text_dllid: 2
        table_contents @ 0x354: 
            alliance: 0
            empire: 1
            refined_material_cost: 2
            maintenance_cost: 1
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 0
            espionage_base: 55
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_training_base: 0
            troop_training_variance: 0
            facility_design_base: 0
            facility_design_variance: 0
            combat_base: 70
            combat_variance: 0
            leadership_base: 0
            leadership_variance: 0
            loyalty_base: 100
            loyalty_variance: 0
            mission_id: 2048
    - 
        id: 9
        u32 @ 0x3B4: 1
        production: 41
        next_production: 42
        type: 60
        text_resid: 9604
        text_dllid: 2
        table_contents @ 0x3C8: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 0
            espionage_base: 0
            espionage_variance: 0
            ship_design_base: 0
            ship_design_variance: 0
            troop_training_base: 0
            troop_training_variance: 0
            facility_design_base: 0
            facility_design_variance: 0
            combat_base: 0
            combat_variance: 0
            leadership_base: 0
            leadership_variance: 0
            loyalty_base: 100
            loyalty_variance: 0
            mission_id: 4096
```

> [!NOTE]
> the mission_id links to the mission_id in missnsd.