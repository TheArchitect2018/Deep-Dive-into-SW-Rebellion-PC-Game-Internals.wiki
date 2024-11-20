Rescue Mission Table. Used to seed initial planets for raw materials and energy. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

### contents
```
entry: 1,  value1: 0,   value2: 1
entry: 2,  value1: 25,  value2: 2
entry: 3,  value1: 50,  value2: 3
entry: 4,  value1: 75,  value2: 4
```

### logic
the code can be found in sub_558660() and the logic is as follows:

```c++
int sub_558660(int *param_1, int *param_2, int param_3, int param_4)
{
  int rc;
  int random;
  int output = 0;

  random = get_random(1 + 99);
  rc = get_value_from_table(RESRC_TABLE, random, &output);  
  if (rc != 0) {
    switch(*output) {
       case 1: // system raw materials min
         if (param_3 && (GENERAL_PARAM_7711 < *param_1)) {
            *param_1 = *param_1 - 1;
         }
         break;

       case 2: // system energy min
         if (param_4 && (GENERAL_PARAM_7713 < *param_2)) {
            *param_2 = *param_2 - 1;
         }
         break;

       case 3: // system raw materials max
         random = *param_1;
         if ((random < GENERAL_PARAM_7712) && (random < *param_2)) {
            *param_1 = random + 1;
         }
         break;

       case 4: // system energy max
         if (*param_2 < GENERAL_PARAM_7714) {
            *param_2 = *param_2 + 1;
         }
         break;
      } 
   }
   return rc;
}
```

see [GENERAL_PARAM_7711](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_7711)