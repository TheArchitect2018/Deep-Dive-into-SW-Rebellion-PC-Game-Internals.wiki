Missions Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
     (11265): return "Move";
     (11266): return "Return";
     (11267): return "Autorouting";
     (11268): return "Adrift";
     (11280): return "Diplomacy";          
     (11281): return "Rescue";   
     (11282): return "Sabotage";  
     (11283): return "Espionage";     
     (11285): return "Reconnaissance";   
     (11286): return "Recruitment"; 
     (11287): return "Abduction";
     (11296): return "Ship Design Research";  
     (11297): return "Facility Design Research"; 
     (11298): return "Troop Training Research";
     (11328): return "Incite Uprising";
     (11329): return "Death Star Sabotage";
     (11330): return "Jedi Training";
     (11331): return "Dagobah";
     (11332): return "Palace";
     (11333): return "Vacation";
     (11334): return "Sabbatical";
     (11392): return "Subdue Uprising";
     (11393): return "Assassination";
     (11394): return "Pickup";
     (11395): return "Bounty";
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
    u32 mission_id;
    u32 unknown_value1;
    u32 points_base;
    u32 points_var;
    u32 can_continue;
    u32 flag1;
    u32 flag2;
    u32 flag3;
    u32 return_abort;
    u32 return_complete;
    u32 target_known;
    u32 target_planet;
    u32 target_flag2;
    u32 friendly;
    u32 neutral;
    u32 hostile;
    u32 unknown_value2;
    u32 abort_on_blockade;
    u32 can_escape;
    u32 can_kill;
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
|--------------|------|------|--------------------------
| `0x41000001` | 1    | 65   | Move                     
| `0x42000002` | 2    | 66   | Return                   
| `0x43000003` | 3    | 67   | Autorouting              
| `0x44000004` | 4    | 81   | Adrift                   
| `0x51000010` | 16   | 81   | Diplomacy                
| `0x61000011` | 17   | 97   | Rescue                   
| `0x69000012` | 18   | 105  | Sabotage                 
| `0x52000013` | 19   | 82   | Espionage                
| `0x54000015` | 21   | 84   | Reconnaissance           
| `0x55000016` | 22   | 85   | Recruitment              
| `0x62000017` | 23   | 98   | Abduction                   
| `0x53000020` | 32   | 83   | Ship Design Research     
| `0x53000021` | 33   | 83   | Facility Design Research 
| `0x53000022` | 34   | 83   | Troop Training Research  
| `0x56000040` | 64   | 86   | Incite Uprising          
| `0x6a000041` | 65   | 106  | Death Star Sabotage      
| `0x58000042` | 66   | 88   | Jedi Training            
| `0x71000043` | 67   | 113  | Dagobah                  
| `0x64000044` | 68   | 100  | Palace                   
| `0x72000045` | 69   | 114  | Vacation                 
| `0x72000046` | 70   | 114  | Sabbatical               
| `0x57000080` | 128  | 87   | Subdue Uprising          
| `0x63000081` | 129  | 99   | Assassination            
| `0x73000082` | 130  | 115  | Pickup                   
| `0x65000083` | 131  | 101  | Bounty       

### Contents
```yaml
---
header: 
    magic: 1
    entries: 25
    current_type: 64
    sibling_type: 128
list: 
    - 
        id: 1
        u32 @ 0x14: 1
        production: 0
        next_production: 0
        type: 65
        text_resid: 11265
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 1
            mission_id: 3855
            unknown_value1: 65536
            points_base: 0
            points_var: 0
            can_continue: 0
            flag1: 1
            flag2: 1
            flag3: 0
            return_abort: 0
            return_complete: 1
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 2
        u32 @ 0x84: 1
        production: 0
        next_production: 0
        type: 66
        text_resid: 11266
        text_dllid: 2
        table_contents @ 0x98: 
            alliance: 1
            empire: 1
            mission_id: 7951
            unknown_value1: 65536
            points_base: 0
            points_var: 0
            can_continue: 0
            flag1: 1
            flag2: 1
            flag3: 0
            return_abort: 0
            return_complete: 1
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 3
        u32 @ 0xF4: 1
        production: 0
        next_production: 0
        type: 67
        text_resid: 11267
        text_dllid: 2
        table_contents @ 0x108: 
            alliance: 1
            empire: 1
            mission_id: 3855
            unknown_value1: 65536
            points_base: 0
            points_var: 0
            can_continue: 0
            flag1: 1
            flag2: 1
            flag3: 0
            return_abort: 0
            return_complete: 1
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 4
        u32 @ 0x164: 1
        production: 0
        next_production: 0
        type: 68
        text_resid: 11268
        text_dllid: 2
        table_contents @ 0x178: 
            alliance: 1
            empire: 1
            mission_id: 3855
            unknown_value1: 65536
            points_base: 0
            points_var: 0
            can_continue: 0
            flag1: 1
            flag2: 1
            flag3: 0
            return_abort: 0
            return_complete: 1
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 16
        u32 @ 0x1D4: 1
        production: 0
        next_production: 0
        type: 81
        text_resid: 11280
        text_dllid: 2
        table_contents @ 0x1E8: 
            alliance: 1
            empire: 1
            mission_id: 0
            unknown_value1: 65536
            points_base: 5
            points_var: 10
            can_continue: 1
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 1
            target_known: 1
            target_planet: 1
            target_flag2: 1
            friendly: 1
            neutral: 1
            hostile: 0
            unknown_value2: 0
            abort_on_blockade: 1
            can_escape: 0
            can_kill: 0
    - 
        id: 17
        u32 @ 0x244: 1
        production: 0
        next_production: 0
        type: 97
        text_resid: 11281
        text_dllid: 2
        table_contents @ 0x258: 
            alliance: 1
            empire: 1
            mission_id: 2050
            unknown_value1: 65536
            points_base: 1
            points_var: 6
            can_continue: 0
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 0
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 0
            hostile: 1
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 1
            can_kill: 0
    - 
        id: 18
        u32 @ 0x2B4: 1
        production: 0
        next_production: 0
        type: 105
        text_resid: 11282
        text_dllid: 2
        table_contents @ 0x2C8: 
            alliance: 1
            empire: 1
            mission_id: 1026
            unknown_value1: 65536
            points_base: 1
            points_var: 2
            can_continue: 0
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 0
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 1
            hostile: 1
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 19
        u32 @ 0x324: 1
        production: 0
        next_production: 0
        type: 82
        text_resid: 11283
        text_dllid: 2
        table_contents @ 0x338: 
            alliance: 1
            empire: 1
            mission_id: 520
            unknown_value1: 65536
            points_base: 1
            points_var: 20
            can_continue: 0
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 0
            target_known: 1
            target_planet: 0
            target_flag2: 0
            friendly: 1
            neutral: 1
            hostile: 1
            unknown_value2: 1
            abort_on_blockade: 1
            can_escape: 0
            can_kill: 0
    - 
        id: 21
        u32 @ 0x394: 1
        production: 0
        next_production: 0
        type: 84
        text_resid: 11285
        text_dllid: 2
        table_contents @ 0x3A8: 
            alliance: 1
            empire: 1
            mission_id: 260
            unknown_value1: 0
            points_base: 1
            points_var: 5
            can_continue: 0
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 0
            target_known: 0
            target_planet: 0
            target_flag2: 0
            friendly: 0
            neutral: 1
            hostile: 1
            unknown_value2: 1
            abort_on_blockade: 1
            can_escape: 0
            can_kill: 0
    - 
        id: 22
        u32 @ 0x404: 1
        production: 0
        next_production: 0
        type: 85
        text_resid: 11286
        text_dllid: 2
        table_contents @ 0x418: 
            alliance: 1
            empire: 1
            mission_id: 0
            unknown_value1: 65536
            points_base: 5
            points_var: 20
            can_continue: 0
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 1
            target_known: 1
            target_planet: 1
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 1
            abort_on_blockade: 1
            can_escape: 0
            can_kill: 0
    - 
        id: 23
        u32 @ 0x474: 1
        production: 0
        next_production: 0
        type: 98
        text_resid: 11287
        text_dllid: 2
        table_contents @ 0x488: 
            alliance: 1
            empire: 1
            mission_id: 2050
            unknown_value1: 65536
            points_base: 1
            points_var: 2
            can_continue: 0
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 0
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 0
            hostile: 1
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 1
    - 
        id: 32
        u32 @ 0x4E4: 1
        production: 0
        next_production: 0
        type: 83
        text_resid: 11296
        text_dllid: 2
        table_contents @ 0x4F8: 
            alliance: 1
            empire: 1
            mission_id: 0
            unknown_value1: 65536
            points_base: 10
            points_var: 10
            can_continue: 1
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 1
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 1
            abort_on_blockade: 1
            can_escape: 0
            can_kill: 0
    - 
        id: 33
        u32 @ 0x554: 1
        production: 0
        next_production: 0
        type: 83
        text_resid: 11297
        text_dllid: 2
        table_contents @ 0x568: 
            alliance: 1
            empire: 1
            mission_id: 0
            unknown_value1: 65536
            points_base: 10
            points_var: 10
            can_continue: 1
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 1
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 1
            abort_on_blockade: 1
            can_escape: 0
            can_kill: 0
    - 
        id: 34
        u32 @ 0x5C4: 1
        production: 0
        next_production: 0
        type: 83
        text_resid: 11298
        text_dllid: 2
        table_contents @ 0x5D8: 
            alliance: 1
            empire: 1
            mission_id: 0
            unknown_value1: 65536
            points_base: 10
            points_var: 10
            can_continue: 1
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 1
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 1
            abort_on_blockade: 1
            can_escape: 0
            can_kill: 0
    - 
        id: 64
        u32 @ 0x634: 1
        production: 0
        next_production: 0
        type: 86
        text_resid: 11328
        text_dllid: 2
        table_contents @ 0x648: 
            alliance: 1
            empire: 1
            mission_id: 1025
            unknown_value1: 65536
            points_base: 2
            points_var: 10
            can_continue: 1
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 1
            target_known: 1
            target_planet: 1
            target_flag2: 1
            friendly: 0
            neutral: 0
            hostile: 1
            unknown_value2: 1
            abort_on_blockade: 1
            can_escape: 0
            can_kill: 0
    - 
        id: 65
        u32 @ 0x6A4: 1
        production: 0
        next_production: 0
        type: 106
        text_resid: 11329
        text_dllid: 2
        table_contents @ 0x6B8: 
            alliance: 1
            empire: 0
            mission_id: 2
            unknown_value1: 65536
            points_base: 1
            points_var: 1
            can_continue: 0
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 0
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 0
            hostile: 1
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 66
        u32 @ 0x714: 1
        production: 0
        next_production: 0
        type: 88
        text_resid: 11330
        text_dllid: 2
        table_contents @ 0x728: 
            alliance: 1
            empire: 1
            mission_id: 0
            unknown_value1: 65536
            points_base: 60
            points_var: 30
            can_continue: 0
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 1
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 1
            abort_on_blockade: 1
            can_escape: 0
            can_kill: 0
    - 
        id: 67
        u32 @ 0x784: 1
        production: 0
        next_production: 0
        type: 113
        text_resid: 11331
        text_dllid: 2
        table_contents @ 0x798: 
            alliance: 1
            empire: 0
            mission_id: 0
            unknown_value1: 65536
            points_base: 100
            points_var: 0
            can_continue: 0
            flag1: 1
            flag2: 1
            flag3: 0
            return_abort: 2
            return_complete: 1
            target_known: 0
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 1
            hostile: 0
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 68
        u32 @ 0x7F4: 1
        production: 0
        next_production: 0
        type: 100
        text_resid: 11332
        text_dllid: 2
        table_contents @ 0x808: 
            alliance: 1
            empire: 0
            mission_id: 0
            unknown_value1: 65536
            points_base: 5
            points_var: 10
            can_continue: 0
            flag1: 1
            flag2: 1
            flag3: 0
            return_abort: 2
            return_complete: 1
            target_known: 0
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 0
            hostile: 1
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 1
            can_kill: 0
    - 
        id: 69
        u32 @ 0x864: 1
        production: 0
        next_production: 0
        type: 114
        text_resid: 11333
        text_dllid: 2
        table_contents @ 0x878: 
            alliance: 1
            empire: 0
            mission_id: 0
            unknown_value1: 65536
            points_base: 60
            points_var: 0
            can_continue: 0
            flag1: 1
            flag2: 1
            flag3: 0
            return_abort: 2
            return_complete: 1
            target_known: 0
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 1
            hostile: 0
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 70
        u32 @ 0x8D4: 1
        production: 0
        next_production: 0
        type: 114
        text_resid: 11334
        text_dllid: 2
        table_contents @ 0x8E8: 
            alliance: 1
            empire: 0
            mission_id: 0
            unknown_value1: 65536
            points_base: 1000
            points_var: 0
            can_continue: 0
            flag1: 1
            flag2: 1
            flag3: 0
            return_abort: 2
            return_complete: 1
            target_known: 0
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 1
            hostile: 0
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 128
        u32 @ 0x944: 1
        production: 0
        next_production: 0
        type: 87
        text_resid: 11392
        text_dllid: 2
        table_contents @ 0x958: 
            alliance: 1
            empire: 1
            mission_id: 1025
            unknown_value1: 65536
            points_base: 2
            points_var: 10
            can_continue: 1
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 1
            target_known: 1
            target_planet: 1
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 1
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 129
        u32 @ 0x9B4: 1
        production: 0
        next_production: 0
        type: 99
        text_resid: 11393
        text_dllid: 2
        table_contents @ 0x9C8: 
            alliance: 0
            empire: 1
            mission_id: 2048
            unknown_value1: 65536
            points_base: 1
            points_var: 1
            can_continue: 0
            flag1: 0
            flag2: 1
            flag3: 1
            return_abort: 1
            return_complete: 0
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 0
            hostile: 1
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 1
    - 
        id: 130
        u32 @ 0xA24: 1
        production: 0
        next_production: 0
        type: 115
        text_resid: 11394
        text_dllid: 2
        table_contents @ 0xA38: 
            alliance: 0
            empire: 1
            mission_id: 0
            unknown_value1: 65536
            points_base: 0
            points_var: 0
            can_continue: 0
            flag1: 1
            flag2: 1
            flag3: 0
            return_abort: 2
            return_complete: 1
            target_known: 0
            target_planet: 0
            target_flag2: 1
            friendly: 1
            neutral: 0
            hostile: 0
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 0
    - 
        id: 131
        u32 @ 0xA94: 1
        production: 0
        next_production: 0
        type: 101
        text_resid: 11395
        text_dllid: 2
        table_contents @ 0xAA8: 
            alliance: 0
            empire: 1
            mission_id: 4096
            unknown_value1: 65536
            points_base: 0
            points_var: 0
            can_continue: 0
            flag1: 1
            flag2: 0
            flag3: 0
            return_abort: 2
            return_complete: 0
            target_known: 1
            target_planet: 0
            target_flag2: 1
            friendly: 0
            neutral: 0
            hostile: 1
            unknown_value2: 0
            abort_on_blockade: 0
            can_escape: 0
            can_kill: 1
```

> [!NOTE]
> there is a link between missnsd->mission_id and specfcsd->mission_id 