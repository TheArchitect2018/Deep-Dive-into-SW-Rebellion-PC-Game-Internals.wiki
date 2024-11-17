Capital Ship CRHT, used during system bombardment. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: 0,  value2: 2
entry: 2,  value1: 16, value2: 3
entry: 3,  value1: 31, value2: 4
entry: 4,  value1: 41, value2: 5
entry: 5,  value1: 46, value2: 6
```

### logic
the code can be found in sub_556d50() and the logic is as follows:

```c++
int sub_556d50(int param1, int param2, int *output) {

  int random;
  int prcnt;

  if (param1 < 1) {
    *output = 7;
    return 1;
  }
  if (param2 == 0) {
    *output = 1;
    return 1;
  }

  random = get_random(1 + GENERAL_PARAM_2049);
  prcnt = get_percent(param2, param2 + param1);  // percent = (param2 * 100) / (param2 + param1)
  
  if (GENERAL_PARAM_2050 <= prcnt + random) {
     
     random = get_random(1 + GENERAL_PARAM_2051);
     
     table_ptr = get_param_table(CSCRHT_TABLE, random); // random < value1
     if (table_ptr != NULL) {
        *output = table_ptr->value2;
     }
     else {
         return 0;
     }
  }
  return 1;
}
```

see also [GENERAL_PARAM_2049](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_2049), [GENERAL_PARAM_2050](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_2050), [GENERAL_PARAM_2051](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_2051)

> [!NOTE]
> there is additional logic located in the sub_500a80() that has a switch statement from 1 to 7 to process the results.