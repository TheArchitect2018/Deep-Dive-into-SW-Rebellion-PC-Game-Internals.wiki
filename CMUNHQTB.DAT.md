common units hq table. deploy units on the Alliance HQ system. see structure format [SeedFamilyTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/SeedFamilyTableEntry)

### contents
```
entry: 1, rnd_threshold: 1, items: 10
  0x00000000 id: 0 type: 0 (Null)
  0x10000002 id: 2 type: 16 (Alliance Army Regiment)
  0x10000002 id: 2 type: 16 (Alliance Army Regiment)
  0x10000001 id: 1 type: 16 (Alliance Fleet Regiment)
  0x1c000003 id: 3 type: 28 (X-wing)
  0x1c000003 id: 3 type: 28 (X-wing)
  0x1c000003 id: 3 type: 28 (X-wing)
  0x1c000003 id: 3 type: 28 (X-wing)
  0x1c000004 id: 4 type: 28 (Y-wing)
  0x1c000004 id: 4 type: 28 (Y-wing)
```

### logic
the code can be found in sub_519f90()/sub_51b090() and the logic is as follows:

```c++
sub_519f90() {
   System *system = get_alliance_hq_system();
  
   sub_51b090(system, CMUNHQ_TABLE, GENERAL_PARAM_5132, GENERAL_PARAM_5133));
}

sub_51b090(System *system, int table_id, int min_units, max_units) {
   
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

> [!NOTE]
> The null entry appears to force the units to seed to the planet vs a fleet (if one is in orbit). 