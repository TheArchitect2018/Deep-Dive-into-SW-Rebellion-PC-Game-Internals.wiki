Resource Correction Table. Used by the ai to adjust resource availability on core systems. Hits very random and not that often. see structure format [IntTableEntry](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/IntTableEntry)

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
int sub_558660(int *materials,int *energy,int mines,int facilities)
{
  int random;
  uint rc;
  int *value;
  int value_on_stack;
  
                    /* int value_on_stack;
                       int *value = &value_on_stack;
                       
                       both will be the result from the RERSC_TABLE randomly selected */
  value = &value_on_stack;
  random = roll_dice();
  rc = get_value_from_table(RESRC_TABLE,random,value);
  if (rc != 0) {
    switch(value_on_stack) {
    case 1:
                    /* GENERAL_PARAM_7711_CORE_SYSTEMS_RAW_MATERIALS_MIN = 0 */
      if ((mines != 0) && (GENERAL_PARAM_7711_CORE_SYSTEMS_RAW_MATERIALS_MIN < *materials)) {
                    /* decrement materials if we have mines and above min */
        *materials = *materials + -1;
        return rc;
      }
      break;
    case 2:
                    /* GENERAL_PARAM_7713_SYSTEM_ENERGY_MIN = 0 */
      if ((facilities != 0) && (GENERAL_PARAM_7713_SYSTEM_ENERGY_MIN < *energy)) {
                    /* decrement energy if we have facilities and above min */
        *energy = *energy + -1;
        return rc;
      }
      break;
    case 3:
      random = *materials;
                    /* GENERAL_PARAM_7712_CORE_SYSTEMS_RAW_MATERIALS_MAX = 15 */
      if ((random < GENERAL_PARAM_7712_CORE_SYSTEMS_RAW_MATERIALS_MAX) && (random < *energy)) {
                    /* increment materials if below max and still below energy */
        *materials = random + 1;
        return rc;
      }
      break;
    case 4:
                    /* GENERAL_PARAM_7714_SYSTEM_ENERGY_MAX = 15 */
      if (*energy < GENERAL_PARAM_7714_SYSTEM_ENERGY_MAX) {
                    /* increment energy if below max */
        *energy = *energy + 1;
      }
    }
  }
  return rc;
}
```

see [GENERAL_PARAM_7711](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_7711)