Fleet Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
     (11523): return "Fleet";
     (0): return "Null";         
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
| `0x08000004` | 4    | 8    | Fleet
| `0x00000005` | 5    | 0    | Null

### Contents
```yaml
---
header: 
    magic: 1
    entries: 2
    current_type: 8
    sibling_type: 16
list: 
    - 
        id: 4
        u32 @ 0x14: 1
        production: 0
        next_production: 0
        type: 8
        text_resid: 11523
        text_dllid: 2
    - 
        id: 5
        u32 @ 0x2C: 1
        production: 0
        next_production: 0
        type: 0
        text_resid: 0
        text_dllid: 2
```

> [!NOTE] 
> This is like a fleet “template” and 0x08000004 defines the “fleet,” which includes at least one capital ship.