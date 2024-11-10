Used to define a pair of values that are used to calculate an outcomes. 

### ImHex Pattern Editor:
<img width="553" alt="example" src="https://github.com/user-attachments/assets/ce112c20-525d-4691-9c9c-f21851042c18">

```cpp
struct int_table_header {
    u32 magic [[color("000000")]];
    u32 entries [[color("FF00FF")]];
    u32 name_len [[color("0000FF")]];
    char name[name_len] [[color("00FF00")]];
};

struct int_table_entry {
    u32 entry [[color("FF00FF")]];
    u32 [[color("000000")]];
    s32 value1 [[color("FF0000")]];
    s32 value2 [[color("00FF00")]];
};

int_table_header header @ 0x00;;
int_table_entry list[header.entries] @ (0x00 + sizeof(header));
```

example data definition:
```yaml
---
header: 
    magic: 1
    entries: 12
    name_len: 13
    name: "IntTableEntry"
list: 
    - 
        entry: 1
        u32 @ 0x1D: 1
        value1: -100
        value2: 5
    - 
        entry: 2
        u32 @ 0x2D: 1
        value1: -80
        value2: 10
    - 
        entry: 3
        u32 @ 0x3D: 1
        value1: -60
        value2: 20
```
