Uprising 1 Table used to calculate uprising values. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: 1,  value2: 0
entry: 2,  value1: 6,  value2: 1
entry: 3,  value1: 10, value2: 2
```

### logic
the code can be found in sub_558460() and the logic is as follows:

```c++
int sub_558460(int param_1, int param_2, int param_3, int param_4, int param_5, int param_6, int param_7, int *output, int *result)
{
   int input = 0;
   int rc = 0;
   int random1;
   int random2;
   int value1 = 0;
   int value2 = 0;

   *outcome = 0; 
   *result = 0;
  
   random1 = get_random(1 + GENERAL_PARAM_7708) + GENERAL_PARAM_7707;
   random2 = get_random(1 + GENERAL_PARAM_7708) + GENERAL_PARAM_7707;

   value1 = (param_3 == 0 || param_1 != 2) ? 1 : GENERAL_PARAM_7680;
   if (param_2 < GENERAL_PARAM_7761) {
      int a1 = GENERAL_PROPERTY_CAT15_7761 - param_2;
      int a2 = -GENERAL_PROPERTY_CAT15_7762;
      value2 = (a2 + a1 - 1) / a2;
   }

   input = random1 + random2 + (value2 - value1 * param_4) + ((param_7 + param_6) - param_5);

   rc = get_value_from_table(UPRIS1_TABLE, input, output); // input < value2
   if (rc) {
      rc = get_value_from_table(UPRIS2_TABLE, input, output); // input < value2
   }
   return rc;
}
```

also see [GENERAL_PARAM_7680](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_7680) and [GENERAL_PARAM_7707](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_7707)