RLEVAD Table, is used in some calculation in some missions. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: -20, value2: 15
entry: 2,  value1: -19, value2: 30
entry: 3,  value1: -9,  value2: 40
entry: 4,  value1: 1,   value2: 50
entry: 5,  value1: 11,  value2: 70
entry: 6,  value1: 21,  value2: 80
entry: 7,  value1: 31,  value2: 85
entry: 8,  value1: 41,  value2: 88
entry: 9,  value1: 51,  value2: 90
entry: 10, value1: 61,  value2: 92
entry: 11, value1: 71,  value2: 94
entry: 12, value1: 81,  value2: 96
entry: 13, value1: 91,  value2: 98
entry: 14, value1: 101, value2: 99
```

### logic
the code can be found in sub_55a770() and the logic is as follows:

```c++
int sub_55a770(int param_1, int param_2, int param_3, int *result) {

   int rc;
   int random;
   int input = param_2 - param_3;
   int output;

   *result = 1;

   rc = get_value_from_table(RLEVAD_TABLE, input, &output); // input < value2
   if (rc) {
       random = get_random(1 + 99);
       *result = (random < *output);  
   }

   return rc;
}
```

> [!NOTE]
> this table seems like it might be for additional calculation when Luke, Emperor or Vader are present in the mission. additional usage in sub_4851a0().