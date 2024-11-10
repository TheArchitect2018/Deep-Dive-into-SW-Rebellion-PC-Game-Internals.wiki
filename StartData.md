Start Data Tables are what defines the in game resources, like planets, characters, and ships. The format of these files shares the same header, and have a common entry header for each item. But the contents will differ by what it defines. 

### ImHex Pattern Editor:
<img width="552" alt="example" src="https://github.com/user-attachments/assets/e547804b-d5c9-44fb-9b55-eb4205980a05">

```cpp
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
};
 
table_header header @ 0x00;
table_entry list[header.entries] @ (0x00 + sizeof(header));
```

example data definition:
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

> [!NOTE]
> the text_resid/text_dllid is a reference to the RT_STRING/DLL.

DLL internal reference-id:

```c++
#define ID_TEXTCOMM_DLL 0x1
#define ID_TEXTSTRA_DLL 0x2
#define ID_TEXTTACT_DLL 0x3
#define ID_ENCYTEXT_DLL 0x4
#define ID_ENCYBMAP_DLL 0x5
#define ID_TACTICAL_DLL 0x6
#define ID_STRATEGY_DLL 0x7
#define ID_COMMON_DLL 0x8
#define ID_SPRITE_DLL 0x9  // ALSPRITE.DLL or EMSPRITE.DLL (based on game type)
#define ID_GOKRES_DLL 0xa
#define ID_REBDLOG_DLL 0xc
#define ID_BRIEF_DLL 0xd   // ALBRIEF.DLL or EMBRIEF.DLL
#define ID_VOICEFX_DLL 0xe // VOICEFXA.DLL or VOICEFXE.DLL
```

The tables are stored as a linked list in memory, if the entry that is being searched is id=578 type=50 (Luke Skywalker), it will first walks the table header until ```type >= current_type && type < sibling_type``` is true, and walks the table items to find id=578.

```mermaid
flowchart TB;
    8[8 fleetsd.dat]-->16;
    16[16 troopsd.dat]-->20;
    20[20 capshpsd.dat]-->28;
    28[28 fightsd.dat]-->32;
    32[32 allfacsd.dat]-->34;
    34[34 deffacsd.dat]-->40;
    40[40 manfacsd.dat]-->44;
    44[44 profacsd.dat]-->48;
    48[48 mjcharsd.dat]-->56;
    56[56 mncharsd.dat]-->60;
    60[60 specfcsd.dat]-->64;
    64[64 missnsd.dat]-->128;
    128[128 sectorsd.dat]-->144;
    144[144 systemsd.dat]-->152a;
    144[144 systemsd.dat]-->152b;
    152a[152 abodesd.dat]-->160;
    152b[152->251 basicsd.dat]-->251;
    160[160 manmgrsd.dat]-->176;
    251[240 uniquesd.dat]-->255;
```
