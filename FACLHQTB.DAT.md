Facilities HQ Table. deploy units on the Alliance HQ system. see structure format [SeedFamilyTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/SeedFamilyTableEntry)

### contents
```
entry: 1, rnd_threshold: 1, items: 2
  0x00000000 id: 0 type: 0 (Null)
  0x20000001 id: 1 type: 32 (Alliance Headquarters)
entry: 2, rnd_threshold: 2, items: 5
  0x00000000 id: 0 type: 0 (Null)
  0x2c000001 id: 1 type: 44 (Mine)
  0x2d000002 id: 2 type: 45 (Refinery)
  0x2a000003 id: 3 type: 42 (Construction Yard)
  0x24000003 id: 3 type: 36 (GenCore Level I) 
```

### logic
the code can be found in sub_519880()/sub_51b090() and the logic is as follows:

```c++
sub_519880() {
   System *system = get_alliance_hq_system();
  
   sub_51b090(system, FACLHQ_TABLE, GENERAL_PARAM_5140, GENERAL_PARAM_5141));
}

sub_51b090(System *system, int table_id, int min_units, int max_units) {
   
   if (min_units <= max_units) {
      do {
         table_ptr = get_param_table(table_id, min_units); // min_units < rnd_threshold        
         if (table_ptr) {
            // add to system
         }

         min_units++;
      } 
      while (min_units <= max_units);
   }
}
```