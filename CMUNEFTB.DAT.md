common units empire fleet table. Deploy fleet units to coruscant. see structure format [SeedFamilyTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/SeedFamilyTableEntry)

### contents
```
entry: 1, rnd_threshold: 1, items: 10
  0x14000085 id: 133 type: 20 (Imperial Star Destroyer)
  0x1c000005 id: 5   type: 28 (TIE Fighter)
  0x1c000005 id: 5   type: 28 (TIE Fighter)
  0x1c000005 id: 5   type: 28 (TIE Fighter)
  0x1c000005 id: 5   type: 28 (TIE Fighter)
  0x1c000005 id: 5   type: 28 (TIE Fighter)
  0x1c000005 id: 5   type: 28 (TIE Fighter)
  0x1c000005 id: 6   type: 16 (Stormtrooper Regiment)
  0x10000006 id: 6   type: 16 (Stormtrooper Regiment)
  0x10000006 id: 6   type: 16 (Stormtrooper Regiment)
```

### logic
the code can be found in sub_51a280()/sub_51b090() and the logic is as follows:

```c++
sub_51a280() {
   System *system = get_system(0x90000109);  // Coruscant
  
   // do some stuff like create a fleet object 0x08000004 (fleet)
   // add it to the system, and other stuff

   sub_51b090(system, CMUNEF_TABLE, GENERAL_PARAM_5138, GENERAL_PARAM_5139));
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