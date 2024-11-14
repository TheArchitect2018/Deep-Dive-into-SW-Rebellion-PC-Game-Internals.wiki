The save game format is a dump of internal states attached to all objects and classes. There are two types of save files: single-player and multi-player. For the most part, the file consists of 32-bit numbers. Wherever a string is needed, it uses a length/contents format. In some cases, lists of objects are stored, which follow a count/list format. the format is very complex, and stores both sides of the galactic view in addition to the events, window position/open status, mission in progress, etc...

## format
<img width="545" alt="example" src="https://github.com/user-attachments/assets/e9b3e862-24eb-4f2a-9d71-29f1ffc927dd">

```c++
struct saved_header {
   u16 name_len;
   char name[name_len];
   u32;
   u32;
   u32 multiplayer;      // 1 = single 2 = multiplayer
   u32 save_game_slot;   // 1, 2, 3 ...
   u32 game_type;        // 1 = alliance 2 = empire
   u32;
};
```

The file always begins with the format described above. This format is also referenced in sub_415470() when generating the list of saved files.

```c++
  sub_005f2fd0(&_ifstream,filename); // open file
    sub_4110f0(local_90,&_ifstream); // read file header
  sub_5f3130(&_ifstream._fd);        // close file
``` 

After the header, there are several settings that are still under investigation. Following these settings, we encounter the first list table:

```c++
#include <std/io.pat>

fn descriptor(u32 value) {
   return std::format("0x{:08x} id: {:d} type: {:d}", value, value & 0xffff, value >> 24);
};

struct saved_asset_entry {
   u32 table_id;
   
   u32;
   u32;
   u32 unit_id [[format("descriptor")]];
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
};

struct saved_settings {
   u32;
   u32;
   u32;
   u32;   
   u32;
   
   u32;
   
   u32;
   
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
      
   u32;
      
   u32;
   u32;
   
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;
   u32;   
   u32;
   u32;
   u32;
   u32;
   
   u32;
   u32;
   u32;
   u32;
   u32;
   
   u32;
   u32;
   u32;
   u32;
   u32;
   
   u32;
   u32;
   u32;
   u32;
   u32;
   
   u32;
   
   u32;
   
   u32;
   
   u32 table_count;
   saved_asset_entry asset_type2[table_count];
   
   u32;
};

saved_header header @ 0x00;
saved_settings saved_settings @ (0x00 + sizeof(header));
```

this table (at least my saved game) had 1261 entries and are read by sub_54d2a0(). The raw entries look like this:

```
87 03 00 00 01 00 00 00 00 00 00 00 49 18 00 2a 01 00 00 00 01 00 00 00 01 00 00 00 01 00 00 00 00 00 00 00 00 00 00 00 7c 03 00 00 02 00 00 00 01 00 37 00
```
 
<img width="1098" alt="example" src="https://github.com/user-attachments/assets/21d09fff-fada-466b-9dc4-c5f00d77502e">


stay tuned for more updates...