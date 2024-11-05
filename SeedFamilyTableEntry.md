# SeedFamilyTableEntry

used to define initial game seeding. the format is usually a list of entries with a rnd_threshold, and a list of game units to assign.

### ImHex Pattern Editor:

<img width="565" alt="example" src="https://github.com/user-attachments/assets/7843bf1a-38ad-4b80-912f-9eaad7ba5f56">

```cpp
#include <std/io.pat>

fn descriptor(u32 value) {
   return std::format("0x{:08x} id: {:d} type: {:d}", value, value & 0xffff, value >> 24);
};

struct seed_family_table_header {
    u32 magic  [[color("000000")]];
    u32 entries [[color("FF00FF")]];
    u32 name_len [[color("0000FF")]];
    char name[name_len] [[color("00FF00")]];
};

struct seed_family_table_item {
    u32 [[color("000000")]];
    u32 [[color("000000")]];
    u32 id [[format("descriptor"),color("FF0000")]];
};

struct seed_family_table_entry {
    u32 entry [[color("FF00FF")]];
    u32 [[color("000000")]];
    s32 rnd_threshold [[color("00FF00")]];
    s32 [[color("000000")]];
    s32 [[color("000000")]];
    s32 count [[color("0000FF")]];
    seed_family_table_item items[count];
};

seed_family_table_header header @ 0x00;;
seed_family_table_entry list[header.entries] @ (0x00 + sizeof(header));
```

example data structure:
```yaml
---
header:
    magic: 1
    entries: 2
    name_len: 20
    name: "SeedFamilyTableEntry"
list:
    -
        entry: 1
        u32 @ 0x24: 1
        rnd_threshold: 1
        s32 @ 0x2C: 1
        s32 @ 0x30: 1
        count: 1
        items:
            -
                u32 @ 0x38: 1
                u32 @ 0x3C: 0
                id: "0x14000045 id: 69 type: 20"
    -
        entry: 2
        u32 @ 0x48: 1
        rnd_threshold: 2
        s32 @ 0x50: 1
        s32 @ 0x54: 1
        count: 3
        items:
            -
                u32 @ 0x5C: 1
                u32 @ 0x60: 0
                id: "0x14000046 id: 70 type: 20"
            -
                u32 @ 0x68: 1
                u32 @ 0x6C: 0
                id: "0x10000001 id: 1 type: 16"
            -
                u32 @ 0x74: 1
                u32 @ 0x78: 0
                id: "0x10000001 id: 1 type: 16"
```