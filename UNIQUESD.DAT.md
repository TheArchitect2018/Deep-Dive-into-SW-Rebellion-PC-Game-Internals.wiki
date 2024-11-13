Universal Queue Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
    (11520): return "Galaxy";
    (11521): return "Unknown Parent";
    (11522): return "Side";
    (11527): return "Mission Mgr";
    (11528): return "System Mgr";
    (11529): return "Character Mgr";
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
| `0xf2000002` | 2    | 242  | Unknown
| `0xf3000003` | 3    | 243  | Side
| `0xf8000008` | 8    | 248  | Mission Mgr
| `0xf9000009` | 9    | 249  | System Mgr
| `0xfa00000a` | 10   | 250  | Character Mgr

### Contents
```yaml
---
header: 
    magic: 1
    entries: 6
    current_type: 240
    sibling_type: 255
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
        id: 8
        u32 @ 0x5C: 1
        production: 0
        next_production: 0
        type: 248
        text_resid: 11527
        text_dllid: 2
    - 
        id: 9
        u32 @ 0x74: 1
        production: 0
        next_production: 0
        type: 249
        text_resid: 11528
        text_dllid: 2
    - 
        id: 10
        u32 @ 0x8C: 1
        production: 0
        next_production: 0
        type: 250
        text_resid: 11529
        text_dllid: 2
```
