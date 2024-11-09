common units alliance fleet table. creates a fleet with units in table and deploys it to Yavin. see structure format [SeedFamilyTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/SeedFamilyTableEntry)

### contents
```
entry: 1, rnd_threshold: 1, items: 1
  0x14000045 id: 69 type: 20 (Corellian Corvette)

entry: 2, rnd_threshold: 2, items: 3
  0x14000046 id: 70 type: 20 (Medium Transport) 
  0x10000001 id: 1 type: 16 (Alliance Fleet Regiment)
  0x10000001 id: 1 type: 16 (Alliance Fleet Regiment)
```

### logic
the code can be found in sub_51a100()/sub_51b090() and the logic is as follows:

```c++
sub_51a100() {
   System *system = get_system(0x92000121);  // Yavin
  
   // do some stuff like create a fleet object 0x08000004 (fleet)
   // add it to the system, and other stuff

   sub_51b090(system, CMUNAF_TABLE, GENERAL_PARAM_5136, GENERAL_PARAM_5137));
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