Used to define initial game system seeding. The format is a list of entries with a rnd_threshold and a game unit to assign with focus on manufacturing and defense facilities.

### ImHex Pattern Editor:

<img width="555" alt="example" src="https://github.com/user-attachments/assets/ceb9246b-a53e-498b-a7e0-b13878961134">

```cpp
#include <std/io.pat>

fn descriptor(u32 value) {
   return std::format("0x{:08x} id: {:d} type: {:d}", value, value & 0xffff, value >> 24);
};

struct seed_table_header {
    u32 magic [[color("000000")]];
    u32 entries [[color("FF00FF")]];
    u32 name_len [[color("0000FF")]];
    char name[name_len] [[color("00FF00")]];
};

struct seed_table_entry {
    u32 entry [[color("FF00FF")]];
    u32 [[color("000000")]];
    u32 rnd_threshold;
    u32 id [[format("descriptor"),color("FF0000")]];     // 12
};

seed_table_header header @ 0x00;
seed_table_entry list[header.entries] @ (0x00 + sizeof(header));
```

example data structure:
```yaml
---
header: 
    magic: 1
    entries: 8
    name_len: 14
    name: "SeedTableEntry"
list: 
    - 
        entry: 1
        u32 @ 0x1E: 1
        rnd_threshold: 0
        id: "0x00000000 id: 0 type: 0"
    - 
        entry: 2
        u32 @ 0x2E: 1
        rnd_threshold: 36
        id: "0x2d000002 id: 2 type: 45"
    - 
        entry: 3
        u32 @ 0x3E: 1
        rnd_threshold: 79
        id: "0x28000001 id: 1 type: 40"
```

> [!NOTE]
> these files seem to have an empty first entry. they are ignored. 