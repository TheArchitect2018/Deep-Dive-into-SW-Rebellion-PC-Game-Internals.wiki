Facility Coruscant Table. used in seeding facilities at Coruscant at the beginning of the game. see structure format [SeedFamilyTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/SeedFamilyTableEntry)

### contents
```
entry: 1, rnd_threshold: 1, items: 2
  0x00000000 id: 0 type: 0 (Null)
  0x2a000003 id: 3 type: 42 (Construction Yard)
```

### logic
the code can be found in sub_519a70()/sub_51b090() and the logic is as follows:

```c++
sub_519f90() {
   System *system = get_system(0x90000109); // Coruscant
  
   sub_51b090(system, FACLCR_TABLE, GENERAL_PARAM_5142, GENERAL_PARAM_5143));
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
