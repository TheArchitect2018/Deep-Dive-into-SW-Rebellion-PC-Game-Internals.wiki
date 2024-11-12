Manufacturing Managers Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
     (11524): return "Construction";
     (11525): return "Shipyard";
     (11526): return "Training";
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
| `0xa0000005` | 5    | 160  | Construction
| `0xa2000006` | 6    | 162  | Shipyard
| `0xa4000007` | 7    | 164  | Training

### Contents
```yaml
---
header: 
    magic: 1
    entries: 3
    current_type: 160
    sibling_type: 176
list: 
    - 
        id: 5
        u32 @ 0x14: 1
        production: 0
        next_production: 0
        type: 160
        text_resid: 11524
        text_dllid: 2
    - 
        id: 6
        u32 @ 0x2C: 1
        production: 0
        next_production: 0
        type: 162
        text_resid: 11525
        text_dllid: 2
    - 
        id: 7
        u32 @ 0x44: 1
        production: 0
        next_production: 0
        type: 164
        text_resid: 11526
        text_dllid: 2
```
