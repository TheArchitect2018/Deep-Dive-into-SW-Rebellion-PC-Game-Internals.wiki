Fighter Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
     (9792): return "A-wing";
     (9793): return "B-wing";
     (9794): return "X-wing";
     (9795): return "Y-wing";
     (9856): return "TIE Fighter";
     (9857): return "TIE Interceptor";
     (9858): return "TIE Bomber";
     (9859): return "TIE Defender";         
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
    u32 shield_strength;
    u32 sublight_engine;
    u32 maneuverability;
    u32 hyperdrive;
    u32 hyperdrive_if_damanged;
    // fore
    u32 turbolaser_fore;
    u32 ion_cannon_fore;
    u32 laser_connon_fore;
    u32 turbolaser_aft;
    // aft
    u32 ion_cannon_aft;
    u32 laser_connon_aft;
    // port
    u32 turbolaser_port;
    u32 ion_cannon_port;
    u32 laser_connon_port;
    // starboard
    u32 turbolaser_starboard;
    u32 ion_cannon_starboard;
    u32 laser_connon_starboard;
    // range
    u32 turbolaser_range;
    u32 ion_connon_range;
    u32 laser_connon_range;
    // strength
    u32 turbolaser_strength;
    u32 ion_connon_strength;
    u32 laser_connon_strength;
    u32 overall_strength;
    //
    u32 torpedoes;
    u32 torpedoes_range;
    u32 squadron_size;
    u32 bombardment_defense;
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
| `0x1c000001` | 1    | 28   | A-wing
| `0x1c000002` | 2    | 28   | B-wing
| `0x1c000003` | 3    | 28   | X-wing
| `0x1c000004` | 4    | 28   | Y-wing
| `0x1c000005` | 5    | 28   | TIE Fighter
| `0x1c000006` | 6    | 28   | TIE Interceptor
| `0x1c000007` | 7    | 28   | TIE Bomber
| `0x1c000008` | 8    | 28   | TIE Defender

### Contents
```yaml
---
header: 
    magic: 1
    entries: 8
    current_type: 28
    sibling_type: 32
list: 
    - 
        id: 1
        u32 @ 0x14: 1
        production: 40
        next_production: 41
        type: 28
        text_resid: 9792
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 0
            refined_material_cost: 5
            maintenance_cost: 4
            research_order: 3
            research_difficulty: 24
            uprising_defense: 0
            detection: 15
            shield_strength: 5
            sublight_engine: 11
            maneuverability: 8
            hyperdrive: 60
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 5
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 12
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 5
            overall_strength: 5
            torpedoes: 0
            torpedoes_range: 0
            squadron_size: 12
            bombardment_defense: 0
    - 
        id: 2
        u32 @ 0xBC: 1
        production: 40
        next_production: 41
        type: 28
        text_resid: 9793
        text_dllid: 2
        table_contents @ 0xD0: 
            alliance: 1
            empire: 0
            refined_material_cost: 7
            maintenance_cost: 8
            research_order: 5
            research_difficulty: 50
            uprising_defense: 0
            detection: 15
            shield_strength: 9
            sublight_engine: 7
            maneuverability: 3
            hyperdrive: 60
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 6
            laser_connon_fore: 8
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 0
            ion_connon_range: 18
            laser_connon_range: 20
            turbolaser_strength: 0
            ion_connon_strength: 6
            laser_connon_strength: 8
            overall_strength: 14
            torpedoes: 12
            torpedoes_range: 7
            squadron_size: 12
            bombardment_defense: 2
    - 
        id: 3
        u32 @ 0x164: 1
        production: 40
        next_production: 41
        type: 28
        text_resid: 9794
        text_dllid: 2
        table_contents @ 0x178: 
            alliance: 1
            empire: 0
            refined_material_cost: 5
            maintenance_cost: 4
            research_order: 0
            research_difficulty: 0
            uprising_defense: 0
            detection: 15
            shield_strength: 5
            sublight_engine: 8
            maneuverability: 5
            hyperdrive: 60
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 8
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 12
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 8
            overall_strength: 8
            torpedoes: 4
            torpedoes_range: 7
            squadron_size: 12
            bombardment_defense: 1
    - 
        id: 4
        u32 @ 0x20C: 1
        production: 40
        next_production: 41
        type: 28
        text_resid: 9795
        text_dllid: 2
        table_contents @ 0x220: 
            alliance: 1
            empire: 0
            refined_material_cost: 5
            maintenance_cost: 4
            research_order: 0
            research_difficulty: 0
            uprising_defense: 0
            detection: 12
            shield_strength: 5
            sublight_engine: 8
            maneuverability: 4
            hyperdrive: 60
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 3
            laser_connon_fore: 5
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 0
            ion_connon_range: 12
            laser_connon_range: 12
            turbolaser_strength: 0
            ion_connon_strength: 3
            laser_connon_strength: 5
            overall_strength: 8
            torpedoes: 8
            torpedoes_range: 7
            squadron_size: 12
            bombardment_defense: 2
    - 
        id: 5
        u32 @ 0x2B4: 1
        production: 40
        next_production: 41
        type: 28
        text_resid: 9856
        text_dllid: 2
        table_contents @ 0x2C8: 
            alliance: 0
            empire: 1
            refined_material_cost: 3
            maintenance_cost: 3
            research_order: 0
            research_difficulty: 0
            uprising_defense: 0
            detection: 12
            shield_strength: 0
            sublight_engine: 9
            maneuverability: 5
            hyperdrive: 0
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 5
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 12
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 5
            overall_strength: 5
            torpedoes: 0
            torpedoes_range: 0
            squadron_size: 12
            bombardment_defense: 0
    - 
        id: 6
        u32 @ 0x35C: 1
        production: 40
        next_production: 41
        type: 28
        text_resid: 9857
        text_dllid: 2
        table_contents @ 0x370: 
            alliance: 0
            empire: 1
            refined_material_cost: 3
            maintenance_cost: 3
            research_order: 3
            research_difficulty: 24
            uprising_defense: 0
            detection: 20
            shield_strength: 0
            sublight_engine: 10
            maneuverability: 8
            hyperdrive: 0
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 8
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 12
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 8
            overall_strength: 8
            torpedoes: 0
            torpedoes_range: 0
            squadron_size: 12
            bombardment_defense: 0
    - 
        id: 7
        u32 @ 0x404: 1
        production: 40
        next_production: 41
        type: 28
        text_resid: 9858
        text_dllid: 2
        table_contents @ 0x418: 
            alliance: 0
            empire: 1
            refined_material_cost: 3
            maintenance_cost: 3
            research_order: 1
            research_difficulty: 8
            uprising_defense: 0
            detection: 12
            shield_strength: 0
            sublight_engine: 7
            maneuverability: 4
            hyperdrive: 0
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 3
            laser_connon_fore: 5
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 0
            ion_connon_range: 12
            laser_connon_range: 12
            turbolaser_strength: 0
            ion_connon_strength: 3
            laser_connon_strength: 5
            overall_strength: 8
            torpedoes: 8
            torpedoes_range: 7
            squadron_size: 12
            bombardment_defense: 2
    - 
        id: 8
        u32 @ 0x4AC: 1
        production: 40
        next_production: 41
        type: 28
        text_resid: 9859
        text_dllid: 2
        table_contents @ 0x4C0: 
            alliance: 0
            empire: 1
            refined_material_cost: 5
            maintenance_cost: 7
            research_order: 8
            research_difficulty: 50
            uprising_defense: 0
            detection: 25
            shield_strength: 5
            sublight_engine: 8
            maneuverability: 6
            hyperdrive: 60
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 10
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 12
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 10
            overall_strength: 10
            torpedoes: 10
            torpedoes_range: 10
            squadron_size: 12
            bombardment_defense: 1
```
