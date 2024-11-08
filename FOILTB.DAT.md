Foil Table. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: -20, value2: 99
entry: 2,  value1: -19, value2: 90
entry: 3,  value1: -9,  value2: 96
entry: 4,  value1: 1,   value2: 94
entry: 5,  value1: 11,  value2: 90
entry: 6,  value1: 21,  value2: 80
entry: 7,  value1: 31,  value2: 70
entry: 8,  value1: 41,  value2: 60
entry: 9,  value1: 51,  value2: 50
entry: 10, value1: 61,  value2: 45
entry: 11, value1: 71,  value2: 40
entry: 12, value1: 81,  value2: 35
entry: 13, value1: 91,  value2: 30
entry: 14, value1: 101, value2: 25
```

### logic
the code can be found in sub_55cc40() and the logic is as follows:

```c++
int sub_55cc40(intt param_1, int multiplier, int param_3, int param_4, int param_5, int param_6, int *outcome, int *output)
{
   int rc;
   int random;

   *outcome = 1;
   *output = 0;

   int prcnt = calculate_value(multiplier,GENERAL_PARAM_3589); // prcnt = (multiplier * GENERAL_PARAM_3589) / 100
   int input = (((param_1 - prcnt) - param_4) - param_5) - GENERAL_PARAM_3584;

   rc = get_value_from_table(FOIL_TABLE, input, output); // input < value2
   if (rc) {
       random = get_random(1 + 99);
       *outcome = (random < *output);  
   }

   return rc;  
}
```
