System Facility Core Table. Manufacturing and defense facilities picked randomly at the start of the game for inner core systems. see structure format [SeedTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/SeedTableEntry) 

### contents
```
entry: 1, rnd_threshold: 0
  0x00000000 id: 0 type: 0 (Null)

entry: 2, rnd_threshold: 36
  0x2d000002 id: 2 type: 45 (Refinery)

entry: 3, rnd_threshold: 79
  0x28000001 id: 1 type: 40 (Orbital Shipyard)

entry: 4, rnd_threshold: 82
  0x29000002 id: 2 type: 41 (Training Facility)

entry: 5, rnd_threshold: 85
  0x2a000003 id: 3 type: 42 (Construction Yard)

entry: 6, rnd_threshold: 88
  0x24000003 id: 3 type: 36 (GenCore Level I)

entry: 7, rnd_threshold: 96
  0x23000002 id: 2 type: 35 (LNR Series I)

entry: 8, rnd_threshold: 99
  0x22000001 id: 1 type: 34 (KDY-150)
```

### logic
the code can be found in sub_565530()/sub_557fd0() and the logic is as follows:

```c++
int sub_557fd0(int raw_materials, int mine_count, int *id) {
   int random = get_random(1 + 99);
   if (random < (raw_materials - mine_count) * GENERAL_PARAM_7766) {
      *id = 0x2c000001; // seed mine
      return 1;
   }

   random = get_random(1 + 100);
   table_ptr = get_param_table_with_threshold(SYFCCR_TABLE, random); // random < rnd_threshold
   if (table_ptr && table_ptr->id) {
      *id = table_ptr->id;
      return 1;
   }
   return table_ptr != NULL;
}

int sub_565530() {
   int raw_meterials = get_system_raw_materials();
   int total_energy = get_system_total_energy();
   int i = 0;
   int seed = 1;
   int id = 0;

   do {

     if (total_energy <= i) {
       break;
     }

     int mine_count = get_system_mine_count();
     
     seed = sub_557fd0(raw_materials, mine_count, &id);
     if (seed && id != 0) {
        // seed item
        seed = id != 0;
     }
     i++;

   } while (seed);
}
```