### summary
galaxy seeding, core system raw materials, random

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 9
| 1       | alliance    | easy       | 9
| 2       | alliance    | medium     | 9
| 3       | alliance    | hard       | 9
| 4       | empire      | easy       | 9
| 5       | empire      | medium     | 9
| 6       | empire      | hard       | 9
| 7       | multiplayer |   -        | 9

### usage
```c++
int sub_557e20(int param_1)
{
  int value;
  
  value = get_random(GENERAL_PARAM_7724) + GENERAL_PARAM_7723; // 9 + 5

  // value = std::min(GENERAL_PARAM_7712, std::max(GENERAL_PARAM_7711, value));
  value = sub_53c850(value, GENERAL_PARAM_7711, GENERAL_PARAM_7712); 0 - 15

  // value = std::min(param_1, std::max(GENERAL_PARAM_7711, value));
  value = sub_53c850(value, GENERAL_PARAM_7711, param_1); // 0 - x
  
  return value;
}
```
