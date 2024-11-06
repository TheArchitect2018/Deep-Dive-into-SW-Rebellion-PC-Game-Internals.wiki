common units empire table, are picked randomly at the start of the game. see structure format [SeedFamilyTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/SeedFamilyTableEntry) 

### contents

```
entry: 1, rnd_threshold: 1, items: 1
  0x14000083 id: 131 type: 20 (Imperial Star Destroyer)

entry: 2, rnd_threshold: 9, items: 3
  0x14000084 id: 132 type: 20 (Victory Destroyer)
  0x10000007 id: 7   type: 16 (Imperial Fleet Regiment)
  0x1c000005 id: 5   type: 28 (TIE Fighter)

entry: 3, rnd_threshold: 20, items: 5
  0x14000085 id: 133 type: 20 (Imperial Star Destroyer)
  0x10000006 id: 6   type: 16 (Stormtrooper Regiment)
  0x10000006 id: 6   type: 16 (Stormtrooper Regiment)
  0x1c000005 id: 5   type: 28 (TIE Fighter)
  0x1c000005 id: 5   type: 28 (TIE Fighter)

entry: 4, rnd_threshold: 24, items: 3
  0x1400008e id: 142 type: 20 (Imperial Dreadnaught)
  0x10000007 id: 7   type: 16 (Imperial Fleet Regiment)
  0x1c000005 id: 5   type: 28 (TIE Fighter)

entry: 5, rnd_threshold: 29, items: 3
  0x14000089 id: 137 type: 20 (Galleon)
  0x10000007 id: 7   type: 16 (Imperial Fleet Regiment)
  0x10000007 id: 7   type: 16 (Imperial Fleet Regiment)

entry: 6, rnd_threshold: 39, items: 1
  0x1c000005 id: 5   type: 28 (TIE Fighter)

entry: 7, rnd_threshold: 61, items: 1
  0x10000006 id: 6   type: 16 (Stormtrooper Regiment)

entry: 8, rnd_threshold: 69, items: 1
  0x10000008 id: 8   type: 16 (Imperial Army Regiment)
                
entry: 9, rnd_threshold: 84, items: 1
  0x3c000005 id: 5   type: 60 (Imperial Probe Droid)

entry: 10, rnd_threshold: 89, items: 1
  0x3c000006 id: 6   type: 60 (Imperial Espionage Droid)

entry: 11, rnd_threshold: 94, items: 1
  0x3c000007 id: 7   type: 60 (Imperial Commandos)
                
entry: 12, rnd_threshold: 98, items: 1
  0x3c000008 id: 8   type: 60 (Noghri Death Commandos)
```

### logic
the code can be found in sub_55bf50() and the logic is as follows:

```c++
  int random = get_random(1 + 99);

  for_each(item : table) {
    if (random < item.rnd_threshold) {
       // create fleet, add to fleet or add to system
       break;
    }
  }  
```