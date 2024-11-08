Terrestrial Decoy Table used in calculating decoy value. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: -20, value2: 10
entry: 2,  value1: -19, value2: 20
entry: 3,  value1: -9,  value2: 40
entry: 4,  value1: 0,   value2: 50
entry: 5,  value1: 10,  value2: 60
entry: 6,  value1: 20,  value2: 70
entry: 7,  value1: 30,  value2: 80
entry: 8,  value1: 40,  value2: 90
entry: 9,  value1: 50,  value2: 92
entry: 10, value1: 60,  value2: 94
entry: 11, value1: 70,  value2: 95
entry: 12, value1: 80,  value2: 96
entry: 13, value1: 90,  value2: 98
entry: 14, value1: 100, value2: 99
```

### logic
the code can be found in sub_55cbe0() and the logic is as follows:

```c++
int sub_55cbe0(int param_1, int param_2, int multiplier, int param_4, int fdecoy, int *outcome, int *output)
{
   int rc;
   int random;
   int table_id = fdecoy ? FDECOY_TABLE : TDECOY_TABLE;

   *outcome = 1;
   *output = 0;

   int prcnt = calculate_value(multiplier,GENERAL_PARAM_3588); // prcnt = (multiplier * GENERAL_PARAM_3588) / 100
   int input = (param_2 - param_4) - prcnt;

   rc = get_value_from_table(table_id, input, output); // input < value2
   if (rc) {
       random = get_random(1 + 99);
       *outcome = (random < *output);  
   }

   return rc;  
}
```

> [!NOTE]
> this function is shared with FDECOY and TDECOY based on fdecoy param.