Defines destinations to be used internally.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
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
    entries: 5
    current_type: 152
    sibling_type: 160
list: 
    - 
        id: 1088
        u32 @ 0x14: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11600
        text_dllid: 2
    - 
        id: 1089
        u32 @ 0x2C: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11601
        text_dllid: 2
    - 
        id: 1090
        u32 @ 0x44: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11602
        text_dllid: 2
    - 
        id: 1152
        u32 @ 0x5C: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11616
        text_dllid: 2
    - 
        id: 1153
        u32 @ 0x74: 1
        production: 0
        next_production: 0
        type: 152
        text_resid: 11617
        text_dllid: 2
```

### example usages

sub_549370:
```c++
    local_14[1] = DARTH_VADER;    // 0x35000281
    local_14[0] = MISSION_PICKUP; // 0x73000082
    param_1 = JABBAS_PALACE;      // 0x98000481
```
sub_549010:
```c++
    local_14[1] = LUKE_SKYWALKER;  // 0x32000242
    local_14[0] = MISSION_DAGOBAH; // 0x71000043
    param_1 = DAGOBAH;             // 0x98000441
```
