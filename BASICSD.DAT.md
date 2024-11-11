Basic Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
      (11520): return "Galaxy";
      (11521): return "Unknown Parent";
      (11522): return "Side";
      (11524): return "Construction";
      (11525): return "Shipyard";
      (11526): return "Training";
      (11527): return "Mission Mgr";
      (11528): return "System Mgr";
      (11529): return "Character Mgr";
      (11552): return "Alliance";
      (11584): return "Empire";
      (11600): return "Alliance Jail";
      (11601): return "Dagobah";
      (11602): return "Hermitage";
      (11616): return "Empire Jail";
      (11617): return "Jabba's Palace";      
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

struct table_entry {
    u32 id;
    u32;
    u32 production;
    u32 next_production;
    u32 type;
    u16 text_resid;
    u16 text_dllid;
} [[format("descriptor")]];
 
table_header header @ 0x00;
table_entry list[header.entries] @ (0x00 + sizeof(header));
```

### Summary
| Unique-ID    | Id   | Type | Description
|--------------|------|------|--------------------- 
| `0xf1000001` | 1    | 241  | Galaxy
| `0xf2000002` | 2    | 242  | Unknown Parent
| `0xf3000003` | 3    | 243  | Side
| `0xa0000005` | 5    | 160  | Construction
| `0xa2000006` | 6    | 162  | Shipyard
| `0xa4000007` | 7    | 164  | Training
| `0xf8000008` | 8    | 248  | Mission Mgr
| `0xf9000009` | 9    | 249  | System Mgr
| `0xfa00000a` | 10   | 250  | Character Mgr
| `0xf3000020` | 32   | 243  | Alliance
| `0xf3000040` | 64   | 243  | Empire
| `0x98000440` | 1088 | 152  | Alliance Jail
| `0x98000441` | 1089 | 152  | Dagobah
| `0x98000442` | 1090 | 152  | Hermitage
| `0x98000480` | 1152 | 152  | Empire Jail
| `0x98000481` | 1153 | 152  | Jabba's Palace

### Contents
```yaml
---
header: 
    magic: 1
    entries: 16
    current_type: 152
    sibling_type: 251
list: 
    - 
        id: 1
        u32 @ 0x14: 1
        production: 0
        next_production: 0
        type: 241
        text_resid: 11520
        text_dllid: 2
    - 
        id: 2
        u32 @ 0x2C: 1
        production: 0
        next_production: 0
        type: 242
        text_resid: 11521
        text_dllid: 2
    - 
        id: 3
        u32 @ 0x44: 1
        production: 0
        next_production: 0
        type: 243
        text_resid: 11522
        text_dllid: 2
    - 
        id: 5
        u32 @ 0x5C: 1
        production: 0
        next_production: 0
        type: 160
        text_resid: 11524
        text_dllid: 2
    - 
        id: 6
        u32 @ 0x74: 1
        production: 0
        next_production: 0
        type: 162
        text_resid: 11525
        text_dllid: 2
    - 
        id: 7
        u32 @ 0x8C: 1
        production: 0
        next_production: 0
        type: 164
        text_resid: 11526
        text_dllid: 2
    - 
        id: 8
        u32 @ 0xA4: 1
        production: 0
        next_production: 0
        type: 248
        text_resid: 11527
        text_dllid: 2
    - 
        id: 9
        u32 @ 0xBC: 1
        production: 0
        next_production: 0
        type: 249
        text_resid: 11528
        text_dllid: 2
    - 
        id: 10
        u32 @ 0xD4: 1
        production: 0
        next_production: 0
        type: 250
        text_resid: 11529
        text_dllid: 2
    - 
        id: 32
        u32 @ 0xEC: 1
        production: 0
        next_production: 0
        type: 243
        text_resid: 11552
        text_dllid: 2
    - 
        id: 64
        u32 @ 0x104: 1
        production: 0
        next_production: 0
        type: 243
        text_resid: 11584
        text_dllid: 2
    - 
        id: 1088
        u32 @ 0x11C: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11600
        text_dllid: 2
    - 
        id: 1089
        u32 @ 0x134: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11601
        text_dllid: 2
    - 
        id: 1090
        u32 @ 0x14C: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11602
        text_dllid: 2
    - 
        id: 1152
        u32 @ 0x164: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11616
        text_dllid: 2
    - 
        id: 1153
        u32 @ 0x17C: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11617
        text_dllid: 2
```

### Example Usage

These are used in sub_518b10() and appear to be setting up the game engine's AI.

> [!NOTE]
> Some values overlap with those in uniquesd.dat and abodesd.dat, but the reason for this overlap is currently unknown.
