Sectors Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
    (11648): return "Abrion";
    (11649): return "Atrivis";
    (11650): return "Churba";
    (11651): return "Corellian";
    (11652): return "Calaron";
    (11653): return "Dolomar";
    (11654): return "Dufilvan";
    (11655): return "Fakir";
    (11656): return "Farfin";
    (11657): return "Glythe";
    (11658): return "Jospro";
    (11659): return "Kanchen";
    (11660): return "Mayagil";
    (11661): return "Moddell";
    (11662): return "Orus";
    (11663): return "Quelli";
    (11664): return "Sesswenna";
    (11665): return "Sluis";
    (11666): return "Sumitra";
    (11667): return "Xappyh";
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
    u32 group;
    u32 size;
    u16 x;
    u16 y;      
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
| `0x80000014` | 20   | 128  | Abrion
| `0x80000015` | 21   | 128  | Atrivis
| `0x80000016` | 22   | 128  | Churba
| `0x80000017` | 23   | 128  | Corellian
| `0x80000018` | 24   | 128  | Calaron
| `0x80000019` | 25   | 128  | Dolomar
| `0x8000001a` | 26   | 128  | Dufilvan
| `0x8000001b` | 27   | 128  | Fakir
| `0x8000001c` | 28   | 128  | Farfin
| `0x8000001d` | 29   | 120  | Glythe
| `0x8000001e` | 30   | 128  | Jospro
| `0x8000001f` | 31   | 128  | Kanchen
| `0x80000020` | 32   | 128  | Mayagil
| `0x80000021` | 33   | 128  | Moddell
| `0x80000022` | 34   | 128  | Orus
| `0x80000023` | 35   | 128  | Quelli
| `0x80000024` | 36   | 128  | Sesswenna
| `0x80000025` | 37   | 128  | Sluis
| `0x80000026` | 38   | 120  | Sumitra
| `0x80000027` | 39   | 128  | Xappyh

### Contents
```yaml
---
header: 
    magic: 1
    entries: 20
    current_type: 128
    sibling_type: 144
list: 
    - 
        id: 20
        u32 @ 0x14: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11648
        text_dllid: 2
        table_contents @ 0x28: 
            group: 2
            size: 3
            x: 469
            y: 642
    - 
        id: 21
        u32 @ 0x38: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11649
        text_dllid: 2
        table_contents @ 0x4C: 
            group: 3
            size: 3
            x: 272
            y: 96
    - 
        id: 22
        u32 @ 0x5C: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11650
        text_dllid: 2
        table_contents @ 0x70: 
            group: 2
            size: 1
            x: 132
            y: 417
    - 
        id: 23
        u32 @ 0x80: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11651
        text_dllid: 2
        table_contents @ 0x94: 
            group: 1
            size: 1
            x: 258
            y: 394
    - 
        id: 24
        u32 @ 0xA4: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11652
        text_dllid: 2
        table_contents @ 0xB8: 
            group: 2
            size: 1
            x: 380
            y: 129
    - 
        id: 25
        u32 @ 0xC8: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11653
        text_dllid: 2
        table_contents @ 0xDC: 
            group: 1
            size: 3
            x: 472
            y: 253
    - 
        id: 26
        u32 @ 0xEC: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11654
        text_dllid: 2
        table_contents @ 0x100: 
            group: 2
            size: 1
            x: 359
            y: 663
    - 
        id: 27
        u32 @ 0x110: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11655
        text_dllid: 2
        table_contents @ 0x124: 
            group: 1
            size: 3
            x: 385
            y: 525
    - 
        id: 28
        u32 @ 0x134: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11656
        text_dllid: 2
        table_contents @ 0x148: 
            group: 1
            size: 2
            x: 587
            y: 370
    - 
        id: 29
        u32 @ 0x158: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11657
        text_dllid: 2
        table_contents @ 0x16C: 
            group: 2
            size: 2
            x: 596
            y: 253
    - 
        id: 30
        u32 @ 0x17C: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11658
        text_dllid: 2
        table_contents @ 0x190: 
            group: 3
            size: 2
            x: 737
            y: 548
    - 
        id: 31
        u32 @ 0x1A0: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11659
        text_dllid: 2
        table_contents @ 0x1B4: 
            group: 2
            size: 2
            x: 221
            y: 569
    - 
        id: 32
        u32 @ 0x1C4: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11660
        text_dllid: 2
        table_contents @ 0x1D8: 
            group: 2
            size: 1
            x: 488
            y: 129
    - 
        id: 33
        u32 @ 0x1E8: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11661
        text_dllid: 2
        table_contents @ 0x1FC: 
            group: 3
            size: 1
            x: 191
            y: 148
    - 
        id: 34
        u32 @ 0x20C: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11662
        text_dllid: 2
        table_contents @ 0x220: 
            group: 3
            size: 1
            x: 695
            y: 684
    - 
        id: 35
        u32 @ 0x230: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11663
        text_dllid: 2
        table_contents @ 0x244: 
            group: 3
            size: 2
            x: 113
            y: 277
    - 
        id: 36
        u32 @ 0x254: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11664
        text_dllid: 2
        table_contents @ 0x268: 
            group: 1
            size: 1
            x: 317
            y: 248
    - 
        id: 37
        u32 @ 0x278: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11665
        text_dllid: 2
        table_contents @ 0x28C: 
            group: 1
            size: 1
            x: 526
            y: 532
    - 
        id: 38
        u32 @ 0x29C: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11666
        text_dllid: 2
        table_contents @ 0x2B0: 
            group: 3
            size: 1
            x: 717
            y: 438
    - 
        id: 39
        u32 @ 0x2C0: 1
        production: 0
        next_production: 0
        type: 128
        text_resid: 11667
        text_dllid: 2
        table_contents @ 0x2D4: 
            group: 3
            size: 3
            x: 575
            y: 755
```

> [!NOTE]
> the x, y values are relative to the 640x480 plane, but will need to be scale by x / 1.71 and y / 2.37. the size is used to pick 1=standard, 2=large and 3=huge galaxy.
