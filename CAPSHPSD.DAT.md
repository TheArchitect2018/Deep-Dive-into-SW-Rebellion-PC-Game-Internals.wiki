Capital Ship, defines capital ship characteristics.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
    (10048): return "Mon Calamari Cruiser";
    (10049): return "Bulk Cruiser";
    (10050): return "Assault Frigate";
    (10051): return "Nebulon-B Frigate";
    (10052): return "Alliance Escort Carrier";
    (10053): return "Corellian Corvette";
    (10054): return "Medium Transport";
    (10055): return "Bulk Transport";
    (10056): return "Corellian Gunship";
    (10057): return "Alliance Dreadnaught";
    (10058): return "CC-7700 Frigate";
    (10059): return "Bulwark Battlecruiser";
    (10060): return "Liberator Cruiser";
    (10061): return "CC-9600 Frigate";
    (10062): return "Dauntless Cruiser";
    (10112): return "Strike Cruiser";
    (10113): return "Lancer Frigate";
    (10114): return "Interdictor Cruiser";
    (10115): return "Carrack Light Cruiser";
    (10116): return "Victory Destroyer";
    (10117): return "Imperial Star Destroyer";
    (10118): return "Super Star Destroyer";
    (10119): return "Assault Transport";
    (10120): return "Death Star";
    (10121): return "Galleon";
    (10122): return "Victory II Star Destroyer";
    (10123): return "Imperial II Star Destroyer";
    (10124): return "Star Galleon";
    (10125): return "Imperial Escort Carrier";
    (10126): return "Imperial Dreadnaught";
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
    // aft
    u32 turbolaser_aft;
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
    u32 hull_stregth;
    // 
    u32 tracktor_beam_power;
    u32 tracktor_beam_range;
    u32 gravity_well_projector;
    u32 interdiction_strength;
    u32 bombardment_modifier;
    u32 damage_control;
    u32 weapon_recharge_rate;
    u32 shield_recharge_rate;
    u32 fighter_capacity;
    u32 troop_capacity;
    u32;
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
| `0x14000040` | 64   | 20   | Mon Calamari Cruiser
| `0x14000041` | 65   | 20   | Bulk Cruiser
| `0x14000042` | 66   | 20   | Assault Frigate
| `0x14000043` | 67   | 20   | Nebulon-B Frigate
| `0x14000044` | 68   | 20   | Alliance Escort Carrier
| `0x14000045` | 69   | 20   | Corellian Corvette
| `0x14000046` | 70   | 20   | Medium Transport
| `0x14000047` | 71   | 20   | Bulk Transport
| `0x14000048` | 72   | 20   | Corellian Gunship
| `0x14000049` | 73   | 20   | Alliance Dreadnaught
| `0x1400004a` | 74   | 20   | CC-7700 Frigate
| `0x1400004b` | 75   | 20   | Bulwark Battlecruiser
| `0x1400004c` | 76   | 20   | Liberator Cruiser
| `0x1400004d` | 77   | 20   | CC-9600 Frigate
| `0x1400004e` | 78   | 20   | Dauntless Cruiser
| `0x14000080` | 128  | 20   | Strike Cruiser
| `0x14000081` | 129  | 20   | Lancer Frigate
| `0x14000082` | 130  | 20   | Interdictor Cruiser
| `0x14000083` | 131  | 20   | Carrack Light Cruiser
| `0x14000084` | 132  | 20   | Victory Destroyer
| `0x14000085` | 133  | 20   | Imperial Star Destroyer
| `0x14000086` | 134  | 20   | Super Star Destroyer
| `0x14000087` | 135  | 20   | Assault Transport
| `0x18000088` | 136  | 24   | Death Star
| `0x14000089` | 137  | 20   | Galleon
| `0x1400008a` | 138  | 20   | Victory II Star Destroyer
| `0x1400008b` | 139  | 20   | Imperial II Star Destroyer
| `0x1400008c` | 140  | 20   | Star Galleon
| `0x1400008d` | 141  | 20   | Imperial Escort Carrier
| `0x1400008e` | 142  | 20   | Imperial Dreadnaught

### Contents
```yaml
---
header: 
    magic: 1
    entries: 30
    current_type: 20
    sibling_type: 28
list: 
    - 
        id: 64
        u32 @ 0x14: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10048
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 0
            refined_material_cost: 92
            maintenance_cost: 70
            research_order: 2
            research_difficulty: 24
            uprising_defense: 42
            detection: 10
            shield_strength: 300
            sublight_engine: 4
            maneuverability: 2
            hyperdrive: 60
            hyperdrive_if_damanged: 100
            turbolaser_fore: 60
            ion_cannon_fore: 40
            laser_connon_fore: 0
            turbolaser_aft: 60
            ion_cannon_aft: 40
            laser_connon_aft: 0
            turbolaser_port: 120
            ion_cannon_port: 60
            laser_connon_port: 0
            turbolaser_starboard: 120
            ion_cannon_starboard: 60
            laser_connon_starboard: 0
            turbolaser_range: 50
            ion_connon_range: 35
            laser_connon_range: 0
            turbolaser_strength: 360
            ion_connon_strength: 200
            laser_connon_strength: 0
            overall_strength: 560
            hull_stregth: 2400
            tracktor_beam_power: 2
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 2
            damage_control: 50
            weapon_recharge_rate: 18
            shield_recharge_rate: 15
            fighter_capacity: 3
            troop_capacity: 1
            u32 @ 0xD4: 0
    - 
        id: 65
        u32 @ 0xDC: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10049
        text_dllid: 2
        table_contents @ 0xF0: 
            alliance: 1
            empire: 0
            refined_material_cost: 30
            maintenance_cost: 30
            research_order: 0
            research_difficulty: 0
            uprising_defense: 15
            detection: 10
            shield_strength: 200
            sublight_engine: 3
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 120
            turbolaser_fore: 15
            ion_cannon_fore: 0
            laser_connon_fore: 0
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 30
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 30
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 35
            ion_connon_range: 0
            laser_connon_range: 0
            turbolaser_strength: 75
            ion_connon_strength: 0
            laser_connon_strength: 0
            overall_strength: 75
            hull_stregth: 1200
            tracktor_beam_power: 1
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 1
            damage_control: 5
            weapon_recharge_rate: 6
            shield_recharge_rate: 10
            fighter_capacity: 0
            troop_capacity: 0
            u32 @ 0x19C: 0
    - 
        id: 66
        u32 @ 0x1A4: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10050
        text_dllid: 2
        table_contents @ 0x1B8: 
            alliance: 1
            empire: 0
            refined_material_cost: 60
            maintenance_cost: 60
            research_order: 7
            research_difficulty: 60
            uprising_defense: 30
            detection: 15
            shield_strength: 600
            sublight_engine: 5
            maneuverability: 2
            hyperdrive: 80
            hyperdrive_if_damanged: 120
            turbolaser_fore: 70
            ion_cannon_fore: 50
            laser_connon_fore: 0
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 120
            ion_cannon_port: 40
            laser_connon_port: 0
            turbolaser_starboard: 120
            ion_cannon_starboard: 40
            laser_connon_starboard: 0
            turbolaser_range: 60
            ion_connon_range: 35
            laser_connon_range: 0
            turbolaser_strength: 310
            ion_connon_strength: 130
            laser_connon_strength: 0
            overall_strength: 440
            hull_stregth: 1400
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 2
            damage_control: 30
            weapon_recharge_rate: 16
            shield_recharge_rate: 30
            fighter_capacity: 0
            troop_capacity: 0
            u32 @ 0x264: 0
    - 
        id: 67
        u32 @ 0x26C: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10051
        text_dllid: 2
        table_contents @ 0x280: 
            alliance: 1
            empire: 0
            refined_material_cost: 34
            maintenance_cost: 35
            research_order: 1
            research_difficulty: 12
            uprising_defense: 15
            detection: 30
            shield_strength: 300
            sublight_engine: 3
            maneuverability: 2
            hyperdrive: 80
            hyperdrive_if_damanged: 120
            turbolaser_fore: 80
            ion_cannon_fore: 0
            laser_connon_fore: 60
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 60
            turbolaser_port: 40
            ion_cannon_port: 0
            laser_connon_port: 30
            turbolaser_starboard: 40
            ion_cannon_starboard: 0
            laser_connon_starboard: 30
            turbolaser_range: 60
            ion_connon_range: 0
            laser_connon_range: 17
            turbolaser_strength: 160
            ion_connon_strength: 0
            laser_connon_strength: 180
            overall_strength: 340
            hull_stregth: 600
            tracktor_beam_power: 1
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 1
            damage_control: 20
            weapon_recharge_rate: 12
            shield_recharge_rate: 15
            fighter_capacity: 2
            troop_capacity: 0
            u32 @ 0x32C: 0
    - 
        id: 68
        u32 @ 0x334: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10052
        text_dllid: 2
        table_contents @ 0x348: 
            alliance: 1
            empire: 0
            refined_material_cost: 32
            maintenance_cost: 29
            research_order: 0
            research_difficulty: 0
            uprising_defense: 10
            detection: 10
            shield_strength: 200
            sublight_engine: 2
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 120
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 30
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 60
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 60
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 17
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 150
            overall_strength: 150
            hull_stregth: 900
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 0
            damage_control: 5
            weapon_recharge_rate: 4
            shield_recharge_rate: 10
            fighter_capacity: 6
            troop_capacity: 0
            u32 @ 0x3F4: 0
    - 
        id: 69
        u32 @ 0x3FC: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10053
        text_dllid: 2
        table_contents @ 0x410: 
            alliance: 1
            empire: 0
            refined_material_cost: 14
            maintenance_cost: 23
            research_order: 0
            research_difficulty: 0
            uprising_defense: 7
            detection: 20
            shield_strength: 200
            sublight_engine: 6
            maneuverability: 3
            hyperdrive: 80
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 120
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 90
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 120
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 120
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 17
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 450
            overall_strength: 450
            hull_stregth: 500
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 1
            damage_control: 10
            weapon_recharge_rate: 8
            shield_recharge_rate: 10
            fighter_capacity: 0
            troop_capacity: 0
            u32 @ 0x4BC: 0
    - 
        id: 70
        u32 @ 0x4C4: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10054
        text_dllid: 2
        table_contents @ 0x4D8: 
            alliance: 1
            empire: 0
            refined_material_cost: 10
            maintenance_cost: 12
            research_order: 0
            research_difficulty: 0
            uprising_defense: 3
            detection: 5
            shield_strength: 100
            sublight_engine: 2
            maneuverability: 2
            hyperdrive: 100
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 0
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 30
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 30
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 17
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 60
            overall_strength: 60
            hull_stregth: 360
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 0
            damage_control: 5
            weapon_recharge_rate: 2
            shield_recharge_rate: 5
            fighter_capacity: 0
            troop_capacity: 2
            u32 @ 0x584: 0
    - 
        id: 71
        u32 @ 0x58C: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10055
        text_dllid: 2
        table_contents @ 0x5A0: 
            alliance: 1
            empire: 0
            refined_material_cost: 24
            maintenance_cost: 22
            research_order: 0
            research_difficulty: 0
            uprising_defense: 6
            detection: 1
            shield_strength: 200
            sublight_engine: 1
            maneuverability: 1
            hyperdrive: 90
            hyperdrive_if_damanged: 0
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 0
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
            laser_connon_range: 0
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 0
            overall_strength: 0
            hull_stregth: 600
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 0
            damage_control: 5
            weapon_recharge_rate: 0
            shield_recharge_rate: 10
            fighter_capacity: 0
            troop_capacity: 6
            u32 @ 0x64C: 0
    - 
        id: 72
        u32 @ 0x654: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10056
        text_dllid: 2
        table_contents @ 0x668: 
            alliance: 1
            empire: 0
            refined_material_cost: 10
            maintenance_cost: 23
            research_order: 4
            research_difficulty: 48
            uprising_defense: 5
            detection: 30
            shield_strength: 200
            sublight_engine: 10
            maneuverability: 4
            hyperdrive: 80
            hyperdrive_if_damanged: 160
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 90
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 90
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 150
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 150
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 25
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 480
            overall_strength: 480
            hull_stregth: 300
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 0
            damage_control: 20
            weapon_recharge_rate: 10
            shield_recharge_rate: 10
            fighter_capacity: 0
            troop_capacity: 0
            u32 @ 0x714: 0
    - 
        id: 73
        u32 @ 0x71C: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10057
        text_dllid: 2
        table_contents @ 0x730: 
            alliance: 1
            empire: 0
            refined_material_cost: 44
            maintenance_cost: 33
            research_order: 0
            research_difficulty: 0
            uprising_defense: 19
            detection: 10
            shield_strength: 200
            sublight_engine: 3
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 180
            turbolaser_fore: 40
            ion_cannon_fore: 0
            laser_connon_fore: 0
            turbolaser_aft: 20
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 70
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 70
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 60
            ion_connon_range: 0
            laser_connon_range: 0
            turbolaser_strength: 200
            ion_connon_strength: 0
            laser_connon_strength: 0
            overall_strength: 200
            hull_stregth: 1200
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 1
            damage_control: 10
            weapon_recharge_rate: 7
            shield_recharge_rate: 10
            fighter_capacity: 1
            troop_capacity: 2
            u32 @ 0x7DC: 0
    - 
        id: 74
        u32 @ 0x7E4: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10058
        text_dllid: 2
        table_contents @ 0x7F8: 
            alliance: 1
            empire: 0
            refined_material_cost: 42
            maintenance_cost: 37
            research_order: 6
            research_difficulty: 70
            uprising_defense: 17
            detection: 10
            shield_strength: 300
            sublight_engine: 4
            maneuverability: 1
            hyperdrive: 70
            hyperdrive_if_damanged: 140
            turbolaser_fore: 10
            ion_cannon_fore: 0
            laser_connon_fore: 60
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 90
            turbolaser_port: 20
            ion_cannon_port: 0
            laser_connon_port: 90
            turbolaser_starboard: 20
            ion_cannon_starboard: 0
            laser_connon_starboard: 90
            turbolaser_range: 50
            ion_connon_range: 0
            laser_connon_range: 17
            turbolaser_strength: 50
            ion_connon_strength: 0
            laser_connon_strength: 330
            overall_strength: 380
            hull_stregth: 1400
            tracktor_beam_power: 1
            tracktor_beam_range: 20
            gravity_well_projector: 4
            interdiction_strength: 100
            bombardment_modifier: 1
            damage_control: 30
            weapon_recharge_rate: 8
            shield_recharge_rate: 15
            fighter_capacity: 0
            troop_capacity: 0
            u32 @ 0x8A4: 0
    - 
        id: 75
        u32 @ 0x8AC: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10059
        text_dllid: 2
        table_contents @ 0x8C0: 
            alliance: 1
            empire: 0
            refined_material_cost: 248
            maintenance_cost: 175
            research_order: 11
            research_difficulty: 100
            uprising_defense: 110
            detection: 10
            shield_strength: 1100
            sublight_engine: 3
            maneuverability: 2
            hyperdrive: 60
            hyperdrive_if_damanged: 100
            turbolaser_fore: 600
            ion_cannon_fore: 200
            laser_connon_fore: 0
            turbolaser_aft: 120
            ion_cannon_aft: 80
            laser_connon_aft: 0
            turbolaser_port: 300
            ion_cannon_port: 150
            laser_connon_port: 0
            turbolaser_starboard: 300
            ion_cannon_starboard: 150
            laser_connon_starboard: 0
            turbolaser_range: 70
            ion_connon_range: 40
            laser_connon_range: 0
            turbolaser_strength: 1320
            ion_connon_strength: 580
            laser_connon_strength: 0
            overall_strength: 1900
            hull_stregth: 3000
            tracktor_beam_power: 6
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 4
            damage_control: 40
            weapon_recharge_rate: 80
            shield_recharge_rate: 60
            fighter_capacity: 10
            troop_capacity: 4
            u32 @ 0x96C: 0
    - 
        id: 76
        u32 @ 0x974: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10060
        text_dllid: 2
        table_contents @ 0x988: 
            alliance: 1
            empire: 0
            refined_material_cost: 66
            maintenance_cost: 55
            research_order: 8
            research_difficulty: 80
            uprising_defense: 34
            detection: 10
            shield_strength: 600
            sublight_engine: 4
            maneuverability: 2
            hyperdrive: 80
            hyperdrive_if_damanged: 120
            turbolaser_fore: 40
            ion_cannon_fore: 40
            laser_connon_fore: 0
            turbolaser_aft: 40
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 80
            ion_cannon_port: 80
            laser_connon_port: 0
            turbolaser_starboard: 80
            ion_cannon_starboard: 80
            laser_connon_starboard: 0
            turbolaser_range: 60
            ion_connon_range: 40
            laser_connon_range: 0
            turbolaser_strength: 240
            ion_connon_strength: 200
            laser_connon_strength: 0
            overall_strength: 440
            hull_stregth: 1840
            tracktor_beam_power: 1
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 2
            damage_control: 25
            weapon_recharge_rate: 16
            shield_recharge_rate: 30
            fighter_capacity: 6
            troop_capacity: 3
            u32 @ 0xA34: 0
    - 
        id: 77
        u32 @ 0xA3C: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10061
        text_dllid: 2
        table_contents @ 0xA50: 
            alliance: 1
            empire: 0
            refined_material_cost: 58
            maintenance_cost: 53
            research_order: 9
            research_difficulty: 80
            uprising_defense: 28
            detection: 10
            shield_strength: 600
            sublight_engine: 6
            maneuverability: 2
            hyperdrive: 60
            hyperdrive_if_damanged: 100
            turbolaser_fore: 60
            ion_cannon_fore: 40
            laser_connon_fore: 0
            turbolaser_aft: 40
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 120
            ion_cannon_port: 40
            laser_connon_port: 0
            turbolaser_starboard: 120
            ion_cannon_starboard: 40
            laser_connon_starboard: 0
            turbolaser_range: 75
            ion_connon_range: 35
            laser_connon_range: 0
            turbolaser_strength: 340
            ion_connon_strength: 120
            laser_connon_strength: 0
            overall_strength: 460
            hull_stregth: 1200
            tracktor_beam_power: 1
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 1
            damage_control: 35
            weapon_recharge_rate: 16
            shield_recharge_rate: 30
            fighter_capacity: 0
            troop_capacity: 1
            u32 @ 0xAFC: 0
    - 
        id: 78
        u32 @ 0xB04: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10062
        text_dllid: 2
        table_contents @ 0xB18: 
            alliance: 1
            empire: 0
            refined_material_cost: 136
            maintenance_cost: 90
            research_order: 10
            research_difficulty: 100
            uprising_defense: 62
            detection: 10
            shield_strength: 800
            sublight_engine: 4
            maneuverability: 1
            hyperdrive: 60
            hyperdrive_if_damanged: 100
            turbolaser_fore: 120
            ion_cannon_fore: 60
            laser_connon_fore: 0
            turbolaser_aft: 60
            ion_cannon_aft: 60
            laser_connon_aft: 0
            turbolaser_port: 200
            ion_cannon_port: 200
            laser_connon_port: 0
            turbolaser_starboard: 200
            ion_cannon_starboard: 200
            laser_connon_starboard: 0
            turbolaser_range: 65
            ion_connon_range: 40
            laser_connon_range: 0
            turbolaser_strength: 580
            ion_connon_strength: 520
            laser_connon_strength: 0
            overall_strength: 1100
            hull_stregth: 2200
            tracktor_beam_power: 2
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 2
            damage_control: 45
            weapon_recharge_rate: 40
            shield_recharge_rate: 20
            fighter_capacity: 4
            troop_capacity: 2
            u32 @ 0xBC4: 0
    - 
        id: 128
        u32 @ 0xBCC: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10112
        text_dllid: 2
        table_contents @ 0xBE0: 
            alliance: 0
            empire: 1
            refined_material_cost: 70
            maintenance_cost: 60
            research_order: 9
            research_difficulty: 80
            uprising_defense: 34
            detection: 10
            shield_strength: 600
            sublight_engine: 4
            maneuverability: 2
            hyperdrive: 80
            hyperdrive_if_damanged: 120
            turbolaser_fore: 120
            ion_cannon_fore: 60
            laser_connon_fore: 0
            turbolaser_aft: 80
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 40
            ion_cannon_port: 40
            laser_connon_port: 0
            turbolaser_starboard: 40
            ion_cannon_starboard: 40
            laser_connon_starboard: 0
            turbolaser_range: 60
            ion_connon_range: 60
            laser_connon_range: 0
            turbolaser_strength: 280
            ion_connon_strength: 140
            laser_connon_strength: 0
            overall_strength: 420
            hull_stregth: 1600
            tracktor_beam_power: 3
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 1
            damage_control: 10
            weapon_recharge_rate: 18
            shield_recharge_rate: 30
            fighter_capacity: 1
            troop_capacity: 0
            u32 @ 0xC8C: 0
    - 
        id: 129
        u32 @ 0xC94: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10113
        text_dllid: 2
        table_contents @ 0xCA8: 
            alliance: 0
            empire: 1
            refined_material_cost: 14
            maintenance_cost: 30
            research_order: 2
            research_difficulty: 28
            uprising_defense: 7
            detection: 30
            shield_strength: 300
            sublight_engine: 6
            maneuverability: 3
            hyperdrive: 80
            hyperdrive_if_damanged: 140
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 150
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 150
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 150
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 150
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 17
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 600
            overall_strength: 600
            hull_stregth: 500
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 0
            damage_control: 20
            weapon_recharge_rate: 10
            shield_recharge_rate: 15
            fighter_capacity: 0
            troop_capacity: 0
            u32 @ 0xD54: 0
    - 
        id: 130
        u32 @ 0xD5C: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10114
        text_dllid: 2
        table_contents @ 0xD70: 
            alliance: 0
            empire: 1
            refined_material_cost: 40
            maintenance_cost: 34
            research_order: 6
            research_difficulty: 70
            uprising_defense: 16
            detection: 30
            shield_strength: 600
            sublight_engine: 4
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 100
            turbolaser_fore: 10
            ion_cannon_fore: 0
            laser_connon_fore: 90
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 20
            ion_cannon_port: 10
            laser_connon_port: 60
            turbolaser_starboard: 20
            ion_cannon_starboard: 10
            laser_connon_starboard: 60
            turbolaser_range: 50
            ion_connon_range: 35
            laser_connon_range: 17
            turbolaser_strength: 50
            ion_connon_strength: 20
            laser_connon_strength: 210
            overall_strength: 280
            hull_stregth: 1200
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 4
            interdiction_strength: 100
            bombardment_modifier: 0
            damage_control: 10
            weapon_recharge_rate: 7
            shield_recharge_rate: 15
            fighter_capacity: 0
            troop_capacity: 0
            u32 @ 0xE1C: 0
    - 
        id: 131
        u32 @ 0xE24: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10115
        text_dllid: 2
        table_contents @ 0xE38: 
            alliance: 0
            empire: 1
            refined_material_cost: 26
            maintenance_cost: 24
            research_order: 0
            research_difficulty: 0
            uprising_defense: 13
            detection: 20
            shield_strength: 200
            sublight_engine: 6
            maneuverability: 2
            hyperdrive: 60
            hyperdrive_if_damanged: 120
            turbolaser_fore: 5
            ion_cannon_fore: 0
            laser_connon_fore: 60
            turbolaser_aft: 5
            ion_cannon_aft: 0
            laser_connon_aft: 60
            turbolaser_port: 15
            ion_cannon_port: 0
            laser_connon_port: 90
            turbolaser_starboard: 15
            ion_cannon_starboard: 0
            laser_connon_starboard: 90
            turbolaser_range: 50
            ion_connon_range: 0
            laser_connon_range: 17
            turbolaser_strength: 40
            ion_connon_strength: 0
            laser_connon_strength: 300
            overall_strength: 340
            hull_stregth: 1000
            tracktor_beam_power: 1
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 1
            damage_control: 30
            weapon_recharge_rate: 6
            shield_recharge_rate: 10
            fighter_capacity: 0
            troop_capacity: 0
            u32 @ 0xEE4: 0
    - 
        id: 132
        u32 @ 0xEEC: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10116
        text_dllid: 2
        table_contents @ 0xF00: 
            alliance: 0
            empire: 1
            refined_material_cost: 68
            maintenance_cost: 44
            research_order: 0
            research_difficulty: 0
            uprising_defense: 30
            detection: 10
            shield_strength: 200
            sublight_engine: 3
            maneuverability: 1
            hyperdrive: 60
            hyperdrive_if_damanged: 140
            turbolaser_fore: 120
            ion_cannon_fore: 0
            laser_connon_fore: 0
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 100
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 100
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 50
            ion_connon_range: 0
            laser_connon_range: 0
            turbolaser_strength: 320
            ion_connon_strength: 0
            laser_connon_strength: 0
            overall_strength: 320
            hull_stregth: 1800
            tracktor_beam_power: 2
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 4
            damage_control: 20
            weapon_recharge_rate: 12
            shield_recharge_rate: 10
            fighter_capacity: 2
            troop_capacity: 2
            u32 @ 0xFAC: 0
    - 
        id: 133
        u32 @ 0xFB4: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10117
        text_dllid: 2
        table_contents @ 0xFC8: 
            alliance: 0
            empire: 1
            refined_material_cost: 112
            maintenance_cost: 71
            research_order: 0
            research_difficulty: 0
            uprising_defense: 47
            detection: 10
            shield_strength: 300
            sublight_engine: 4
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 100
            turbolaser_fore: 100
            ion_cannon_fore: 100
            laser_connon_fore: 0
            turbolaser_aft: 40
            ion_cannon_aft: 40
            laser_connon_aft: 0
            turbolaser_port: 60
            ion_cannon_port: 40
            laser_connon_port: 0
            turbolaser_starboard: 60
            ion_cannon_starboard: 40
            laser_connon_starboard: 0
            turbolaser_range: 50
            ion_connon_range: 35
            laser_connon_range: 0
            turbolaser_strength: 260
            ion_connon_strength: 220
            laser_connon_strength: 0
            overall_strength: 480
            hull_stregth: 2750
            tracktor_beam_power: 3
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 2
            damage_control: 30
            weapon_recharge_rate: 20
            shield_recharge_rate: 15
            fighter_capacity: 6
            troop_capacity: 3
            u32 @ 0x1074: 0
    - 
        id: 134
        u32 @ 0x107C: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10118
        text_dllid: 2
        table_contents @ 0x1090: 
            alliance: 0
            empire: 1
            refined_material_cost: 282
            maintenance_cost: 170
            research_order: 11
            research_difficulty: 100
            uprising_defense: 120
            detection: 5
            shield_strength: 1200
            sublight_engine: 2
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 110
            turbolaser_fore: 500
            ion_cannon_fore: 200
            laser_connon_fore: 0
            turbolaser_aft: 150
            ion_cannon_aft: 100
            laser_connon_aft: 0
            turbolaser_port: 300
            ion_cannon_port: 200
            laser_connon_port: 0
            turbolaser_starboard: 300
            ion_cannon_starboard: 200
            laser_connon_starboard: 0
            turbolaser_range: 70
            ion_connon_range: 40
            laser_connon_range: 0
            turbolaser_strength: 1250
            ion_connon_strength: 700
            laser_connon_strength: 0
            overall_strength: 1950
            hull_stregth: 5000
            tracktor_beam_power: 6
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 3
            damage_control: 20
            weapon_recharge_rate: 70
            shield_recharge_rate: 60
            fighter_capacity: 12
            troop_capacity: 9
            u32 @ 0x113C: 0
    - 
        id: 135
        u32 @ 0x1144: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10119
        text_dllid: 2
        table_contents @ 0x1158: 
            alliance: 0
            empire: 1
            refined_material_cost: 12
            maintenance_cost: 29
            research_order: 5
            research_difficulty: 40
            uprising_defense: 5
            detection: 1
            shield_strength: 300
            sublight_engine: 8
            maneuverability: 3
            hyperdrive: 50
            hyperdrive_if_damanged: 100
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 150
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 60
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 60
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 25
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 270
            overall_strength: 270
            hull_stregth: 320
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 0
            damage_control: 10
            weapon_recharge_rate: 10
            shield_recharge_rate: 15
            fighter_capacity: 0
            troop_capacity: 1
            u32 @ 0x1204: 0
    - 
        id: 136
        u32 @ 0x120C: 1
        production: 40
        next_production: 41
        type: 24
        text_resid: 10120
        text_dllid: 2
        table_contents @ 0x1220: 
            alliance: 0
            empire: 1
            refined_material_cost: 584
            maintenance_cost: 600
            research_order: 0
            research_difficulty: 0
            uprising_defense: 250
            detection: 5
            shield_strength: 2000
            sublight_engine: 1
            maneuverability: 0
            hyperdrive: 80
            hyperdrive_if_damanged: 140
            turbolaser_fore: 1400
            ion_cannon_fore: 400
            laser_connon_fore: 0
            turbolaser_aft: 1400
            ion_cannon_aft: 400
            laser_connon_aft: 0
            turbolaser_port: 1400
            ion_cannon_port: 400
            laser_connon_port: 0
            turbolaser_starboard: 1400
            ion_cannon_starboard: 400
            laser_connon_starboard: 0
            turbolaser_range: 60
            ion_connon_range: 40
            laser_connon_range: 0
            turbolaser_strength: 5600
            ion_connon_strength: 1600
            laser_connon_strength: 0
            overall_strength: 7200
            hull_stregth: 25000
            tracktor_beam_power: 15
            tracktor_beam_range: 24
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 15
            damage_control: 60
            weapon_recharge_rate: 180
            shield_recharge_rate: 100
            fighter_capacity: 24
            troop_capacity: 18
            u32 @ 0x12CC: 0
    - 
        id: 137
        u32 @ 0x12D4: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10121
        text_dllid: 2
        table_contents @ 0x12E8: 
            alliance: 0
            empire: 1
            refined_material_cost: 10
            maintenance_cost: 10
            research_order: 0
            research_difficulty: 0
            uprising_defense: 3
            detection: 1
            shield_strength: 100
            sublight_engine: 2
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 140
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 0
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
            laser_connon_range: 0
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 0
            overall_strength: 0
            hull_stregth: 300
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 0
            damage_control: 5
            weapon_recharge_rate: 0
            shield_recharge_rate: 5
            fighter_capacity: 0
            troop_capacity: 2
            u32 @ 0x1394: 0
    - 
        id: 138
        u32 @ 0x139C: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10122
        text_dllid: 2
        table_contents @ 0x13B0: 
            alliance: 0
            empire: 1
            refined_material_cost: 72
            maintenance_cost: 63
            research_order: 7
            research_difficulty: 80
            uprising_defense: 34
            detection: 10
            shield_strength: 600
            sublight_engine: 4
            maneuverability: 2
            hyperdrive: 60
            hyperdrive_if_damanged: 140
            turbolaser_fore: 120
            ion_cannon_fore: 40
            laser_connon_fore: 0
            turbolaser_aft: 80
            ion_cannon_aft: 40
            laser_connon_aft: 0
            turbolaser_port: 80
            ion_cannon_port: 40
            laser_connon_port: 0
            turbolaser_starboard: 80
            ion_cannon_starboard: 40
            laser_connon_starboard: 0
            turbolaser_range: 60
            ion_connon_range: 35
            laser_connon_range: 0
            turbolaser_strength: 360
            ion_connon_strength: 160
            laser_connon_strength: 0
            overall_strength: 520
            hull_stregth: 1800
            tracktor_beam_power: 2
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 5
            damage_control: 25
            weapon_recharge_rate: 16
            shield_recharge_rate: 30
            fighter_capacity: 2
            troop_capacity: 0
            u32 @ 0x145C: 0
    - 
        id: 139
        u32 @ 0x1464: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10123
        text_dllid: 2
        table_contents @ 0x1478: 
            alliance: 0
            empire: 1
            refined_material_cost: 158
            maintenance_cost: 99
            research_order: 10
            research_difficulty: 100
            uprising_defense: 70
            detection: 10
            shield_strength: 800
            sublight_engine: 4
            maneuverability: 1
            hyperdrive: 60
            hyperdrive_if_damanged: 100
            turbolaser_fore: 200
            ion_cannon_fore: 200
            laser_connon_fore: 0
            turbolaser_aft: 60
            ion_cannon_aft: 20
            laser_connon_aft: 0
            turbolaser_port: 120
            ion_cannon_port: 80
            laser_connon_port: 0
            turbolaser_starboard: 120
            ion_cannon_starboard: 80
            laser_connon_starboard: 0
            turbolaser_range: 70
            ion_connon_range: 40
            laser_connon_range: 0
            turbolaser_strength: 500
            ion_connon_strength: 380
            laser_connon_strength: 0
            overall_strength: 880
            hull_stregth: 3000
            tracktor_beam_power: 3
            tracktor_beam_range: 20
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 2
            damage_control: 35
            weapon_recharge_rate: 40
            shield_recharge_rate: 20
            fighter_capacity: 6
            troop_capacity: 3
            u32 @ 0x1524: 0
    - 
        id: 140
        u32 @ 0x152C: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10124
        text_dllid: 2
        table_contents @ 0x1540: 
            alliance: 0
            empire: 1
            refined_material_cost: 15
            maintenance_cost: 20
            research_order: 4
            research_difficulty: 24
            uprising_defense: 5
            detection: 4
            shield_strength: 200
            sublight_engine: 3
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 140
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 0
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 30
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 30
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 30
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 17
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 90
            overall_strength: 90
            hull_stregth: 400
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 0
            damage_control: 5
            weapon_recharge_rate: 1
            shield_recharge_rate: 10
            fighter_capacity: 0
            troop_capacity: 3
            u32 @ 0x15EC: 0
    - 
        id: 141
        u32 @ 0x15F4: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10125
        text_dllid: 2
        table_contents @ 0x1608: 
            alliance: 0
            empire: 1
            refined_material_cost: 34
            maintenance_cost: 30
            research_order: 0
            research_difficulty: 0
            uprising_defense: 11
            detection: 4
            shield_strength: 200
            sublight_engine: 3
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 140
            turbolaser_fore: 0
            ion_cannon_fore: 0
            laser_connon_fore: 30
            turbolaser_aft: 0
            ion_cannon_aft: 0
            laser_connon_aft: 30
            turbolaser_port: 0
            ion_cannon_port: 0
            laser_connon_port: 60
            turbolaser_starboard: 0
            ion_cannon_starboard: 0
            laser_connon_starboard: 60
            turbolaser_range: 0
            ion_connon_range: 0
            laser_connon_range: 17
            turbolaser_strength: 0
            ion_connon_strength: 0
            laser_connon_strength: 180
            overall_strength: 180
            hull_stregth: 1000
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 0
            damage_control: 5
            weapon_recharge_rate: 4
            shield_recharge_rate: 10
            fighter_capacity: 6
            troop_capacity: 0
            u32 @ 0x16B4: 0
    - 
        id: 142
        u32 @ 0x16BC: 1
        production: 40
        next_production: 41
        type: 20
        text_resid: 10126
        text_dllid: 2
        table_contents @ 0x16D0: 
            alliance: 0
            empire: 1
            refined_material_cost: 44
            maintenance_cost: 33
            research_order: 0
            research_difficulty: 0
            uprising_defense: 19
            detection: 10
            shield_strength: 200
            sublight_engine: 3
            maneuverability: 1
            hyperdrive: 80
            hyperdrive_if_damanged: 180
            turbolaser_fore: 40
            ion_cannon_fore: 0
            laser_connon_fore: 0
            turbolaser_aft: 20
            ion_cannon_aft: 0
            laser_connon_aft: 0
            turbolaser_port: 70
            ion_cannon_port: 0
            laser_connon_port: 0
            turbolaser_starboard: 70
            ion_cannon_starboard: 0
            laser_connon_starboard: 0
            turbolaser_range: 60
            ion_connon_range: 0
            laser_connon_range: 0
            turbolaser_strength: 200
            ion_connon_strength: 0
            laser_connon_strength: 0
            overall_strength: 200
            hull_stregth: 1200
            tracktor_beam_power: 0
            tracktor_beam_range: 0
            gravity_well_projector: 0
            interdiction_strength: 0
            bombardment_modifier: 1
            damage_control: 10
            weapon_recharge_rate: 7
            shield_recharge_rate: 10
            fighter_capacity: 1
            troop_capacity: 2
            u32 @ 0x177C: 0
```

