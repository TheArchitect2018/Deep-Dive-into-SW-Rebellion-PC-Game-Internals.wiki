This file contains general configuration values for each game type. Each game type is assigned a number from 1 to 7. Parameters are organized and accessed using a unique param-id.

1. Playing as Alliance on Easy
1. Playing as Alliance on Medium
1. Playing as Alliance on Hard
1. Playing as Empire on Easy
1. Playing as Empire on Medium
1. Playing as Empire on Hard
1. Multiplayer 

### ImHex Pattern Editor:
<img width="549" alt="example" src="https://github.com/user-attachments/assets/1ab27a9a-e63f-4519-bfc4-0e04fef358d4">

```cpp
struct gnprtb_header {
    u32 magic;
    u32 entries [[color("00FFFF")]];
    u32 name_len [[color("FFFF00")]];
    char name[name_len] [[color("FF0000")]];
};

struct gnprtb_entry {
    u32 entry;
    u32;
    u32 param_id;

    // game type 0 (not used)
    s32 [[color("000000")]];
    // player as alliance
    s32 alliance_single_easy [[color("FF0000")]];
    s32 alliance_single_medium [[color("FF0000")]];
    s32 alliance_single_hard [[color("FF0000")]];
    // player as empire
    s32 empire_single_easy [[color("00FF00")]];
    s32 empire_single_medium [[color("00FF00")]];
    s32 empire_single_hard [[color("00FF00")]];
    // multiplayer game
    s32 multiplayer [[color("0000FF")]];
};

gnprtb_header header @ 0x00;
gnprtb_entry list[header.entries] @ (0x00 + sizeof(header));
```

example data definition:
```yaml
---
header: 
    magic: 1
    entries: 213
    name_len: 22
    name: "GeneralParamTableEntry"
list: 
    - 
        entry: 1
        u32 @ 0x26: 1
        param_id: 1
        s32 @ 0x2E: 100
        alliance_single_easy: 100
        alliance_single_medium: 100
        alliance_single_hard: 100
        empire_single_easy: 100
        empire_single_medium: 100
        empire_single_hard: 100
        multiplayer: 100
    - 
        entry: 2
        u32 @ 0x52: 1
        param_id: 512
        s32 @ 0x5A: 5
        alliance_single_easy: 5
        alliance_single_medium: 5
        alliance_single_hard: 5
        empire_single_easy: 5
        empire_single_medium: 5
        empire_single_hard: 5
        multiplayer: 5
```

> [!NOTE]
> Each entry has 1 extra fields after the param-id, it isn't used at all. It may have been used as a "reference" 
> value for the original developers (and perhaps their tools to edit these files). You can think of this as an array of [8] where [0] isn't used.

The parameter values are preloaded each time the game starts. The game_type is stored at address 006b330c and the sub_53caf0()/sub_583e60() retrieves the value.
 
```c++
int sub_53caf0(int param_id, int *value) {
    table_ptr = get_param_table(GNPR_TABLE,param_id);
    *value = sub_583e60(table_ptr, game_type);
}

int sub_583e60(void *table_ptr, int game_type) {
   int offset = game_type * 4 + 36;
   return *(int *)(table_ptr + offset);
}
```

