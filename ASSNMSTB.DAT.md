Assassination Mission Table is used to calculate outcome for assassination missions. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: -100, value2: 5
entry: 2,  value1: -80,  value2: 10
entry: 3,  value1: -60,  value2: 20
entry: 4,  value1: -40,  value2: 30
entry: 5,  value1: -20,  value2: 40
entry: 6,  value1: 0,    value2: 50
entry: 7,  value1: 20,   value2: 60
entry: 8,  value1: 40,   value2: 70
entry: 9,  value1: 50,   value2: 80
entry: 10, value1: 60,   value2: 90
entry: 11, value1: 80,   value2: 95
entry: 12, value1: 100,  value2: 99
```

### logic
the code can be found in sub_55b020() and the logic is as follows:

```c++
sub_55b020(int combat_rating_source, int combat_rating_target, int *result) {

   int input = combat_rating_source - combat_rating_target;
   int output = 0;
   if (get_value_from_table(ASSNMS_TABLE, input, &output)) { // input < value1
      *result = output;
   }
}
```

> [!NOTE]
> there is additional logic in play to make the assassination succeed or fail that can be found in sub_591560(). 
