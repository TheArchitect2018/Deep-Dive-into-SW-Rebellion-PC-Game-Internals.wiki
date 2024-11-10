This file contains configuration values specific to each faction and game type. Each game type is assigned a number from 1 to 7, with distinct values for each faction (Alliance and Empire) within each game. Parameters are organized and accessed using a unique param-id.

1. Playing as Alliance on Easy
1. Playing as Alliance on Medium
1. Playing as Alliance on Hard
1. Playing as Empire on Easy
1. Playing as Empire on Medium
1. Playing as Empire on Hard
1. Multiplayer 

### ImHex Pattern Editor:
<img width="548" alt="example" src="https://github.com/user-attachments/assets/c1b08f20-512d-41d4-ae0d-1365ba34f758">

```cpp
struct sdprtb_header {
    u32 magic;
    u32 entries [[color("00FFFF")]];
    u32 name_len [[color("FFFF00")]];
    char name[name_len] [[color("FF0000")]];
};

struct sdprtb_entry {
    u32 entry;
    u32;
    u32 param_id;
    
    s32 [[color("000000")]]; // game_type 0 alliance (not used)
    s32 [[color("000000")]]; // game_type 0 empire (not used)
    
    // player as alliance
    s32 alliance_single_easy_alliance [[color("FF0000")]];
    s32 alliance_single_easy_empire [[color("FF0000")]];
    s32 alliance_single_medium_alliance [[color("FF0000")]];
    s32 alliance_single_medium_empire [[color("FF0000")]];
    s32 alliance_single_hard_alliance [[color("FF0000")]];
    s32 alliance_single_hard_empire [[color("FF0000")]];    
    // player as empire
    s32 empire_single_easy_alliance [[color("00FF00")]];
    s32 empire_single_easy_empire [[color("00FF00")]];
    s32 empire_single_medium_alliance [[color("00FF00")]];
    s32 empire_single_medium_empire [[color("00FF00")]];
    s32 empire_single_hard_alliance [[color("00FF00")]];
    s32 empire_single_hard_empire [[color("00FF00")]];
    // multiplayer
    s32 multiplayer_alliance [[color("0000FF")]];
    s32 multiplayer_empire [[color("0000FF")]];
};

sdprtb_header header @ 0x00;;
sdprtb_entry list[header.entries] @ (0x00 + sizeof(header));
```

example data definition:
```yaml
---
header:
    magic: 1
    entries: 35
    name_len: 19
    name: "SideParamTableEntry"
list:
    -
        entry: 1
        u32 @ 0x23: 1
        param_id: 2560
        s32 @ 0x2B: 50
        s32 @ 0x2F: 50
        alliance_single_easy_alliance: 50
        alliance_single_easy_empire: 50
        alliance_single_medium_alliance: 50
        alliance_single_medium_empire: 50
        alliance_single_hard_alliance: 50
        alliance_single_hard_empire: 50
        empire_single_easy_alliance: 50
        empire_single_easy_empire: 50
        empire_single_medium_alliance: 50
        empire_single_medium_empire: 50
        empire_single_hard_alliance: 50
        empire_single_hard_empire: 50
        multiplayer_alliance: 50
        multiplayer_empire: 50
    -
        entry: 2
        u32 @ 0x6F: 1
        param_id: 2561
        s32 @ 0x77: 5
        s32 @ 0x7B: 5
        alliance_single_easy_alliance: 5
        alliance_single_easy_empire: 5
        alliance_single_medium_alliance: 5
        alliance_single_medium_empire: 5
        alliance_single_hard_alliance: 5
        alliance_single_hard_empire: 5
        empire_single_easy_alliance: 5
        empire_single_easy_empire: 5
        empire_single_medium_alliance: 5
        empire_single_medium_empire: 5
        empire_single_hard_alliance: 5
        empire_single_hard_empire: 5
        multiplayer_alliance: 5
        multiplayer_empire: 5
```

> [!NOTE]
> Each entry has 2 extra fields after the param-id, they aren't used at all. It may have been used as a "reference" 
> value for the original developers (and perhaps their tools to edit these files). You can think of this as an array of [16] where [0] and [1] isn't used.

The parameter values are preloaded each time the game starts. The game_type is stored at address 006b330c and the sub_53cb40()/sub_5840f0() retrieves the value.
 
```c++
int __cdecl sub_53cb40(int param_id,int for_side,int *value) {
   table_ptr = get_param_table(SDPR_TABLE,param_id);
   *value = sub_5840f0(table_ptr, game_type, for_side);
}

int sub_5840f0(void *table_ptr, int game_type, int for_side) {
   int offset = (for_side + 8 + (game_type * 2)) * 4;
   return *(int *)(table_ptr + offset);
}
```
