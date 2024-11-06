common units alliance table, are picked randomly at the start of the game. see structure format [SeedFamilyTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/SeedFamilyTableEntry) 

### contents

```
entry: 1, rnd_threshold: 1, items: 1
  0x14000041 id: 65 type: 20 (Bulk Cruiser)    
        
entry: 2, rnd_threshold: 9, items: 3
  0x14000044 id: 68 type: 20 (Alliance Escort Carrier)
  0x1c000003 id: 3 type: 28 (X-wing)
  0x1c000004 id: 4 type: 28 (Y-wing)

entry: 3, rnd_threshold: 13, items: 1
  0x14000045 id: 69 type: 20 (Corellian Corvette)

entry: 4, rnd_threshold: 27, items: 3
  0x14000046 id: 70 type: 20 (Medium Transport)
  0x10000002 id: 2 type: 16 (Alliance Army Regiment)
  0x10000002 id: 2 type: 16 (Alliance Army Regiment)

entry: 5, rnd_threshold: 36, items: 1
  0x1c000003 id: 3 type: 28 (X-wing)

entry: 6, rnd_threshold: 40, items: 1
  0x1c000004 id: 4 type: 28 (Y-wing)

entry: 7, rnd_threshold: 54, items: 1
  0x10000001 id: 1 type: 16 (Alliance Fleet Regiment)

entry: 8, rnd_threshold: 58, items: 1
  0x10000002 id: 2 type: 16 (Alliance Army Regiment)

entry: 9, rnd_threshold: 89, items: 1
  0x3c000001 id: 1 type: 60 (Guerrillas)

entry: 10, rnd_threshold: 90, items: 1
  0x3c000002 id: 2 type: 60 (Infiltrators)

entry: 11, rnd_threshold: 93, items: 1
  0x3c000003 id: 3 type: 60 (Longprobe Y-wing Recon Team)

entry: 12, rnd_threshold: 97, items: 1
  0x3c000004 id: 4 type: 60 (Bothan Spies)
```

### logic
the code can be found in sub_55bf00() and the logic is as follows:

```c++
  int random = get_random(1 + 99);

  for_each(item : table) {
    if (random < item.rnd_threshold) {
       // create fleet, add to fleet or add to system
       break;
    }
  }  
```