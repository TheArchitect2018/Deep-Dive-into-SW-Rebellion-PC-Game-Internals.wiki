### summary
unknown, multiplier

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 10
| 1       | alliance    | easy       | 10
| 2       | alliance    | medium     | 10
| 3       | alliance    | hard       | 10
| 4       | empire      | easy       | 10
| 5       | empire      | medium     | 10
| 6       | empire      | hard       | 10
| 7       | multiplayer |   -        | 10

### usage
```c++
int sub_5583c0(int param_1, int param_2, int param_3, int param_4, int param_5, int param_6, int param_7)
{
  int value2;
  int value1;
  
  value = 0;
  value2 = sub_5582e0(param_6, param_1, param_3); // GENERAL_PARAM_7680

  if ((param_2 <= GENERAL_PARAM_7732) && (param_7 == 0)) { // 32

    value1 = GENERAL_PARAM_7737; // 75  

    if ((GENERAL_PARAM_7736 < param_2) && (value1 = GENERAL_PARAM_7733, param_2 <= GENERAL_PARAM_7734)) { // 20, 25, 30
      value1 = GENERAL_PROPERTY_CAT15_7735;
    }

    // 5, 2, 10
    int value3 = ((value1 - param_5 * GENERAL_PARAM_7687) - 
                    value2 * GENERAL_PARAM_7688) - param_4 * GENERAL_PARAM_7686;
    
    // std::min(100, std::max(0, value3))
    value1 = sub_53c830(value3);
  }

  if (param_1 == 2) {
    value1 = -value1;
  }
  return value1;
}
```

see [GENERAL_PARAM_7680](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_7680)