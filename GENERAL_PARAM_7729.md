### summary
galaxy seeding, rim raw material, random

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 14
| 1       | alliance    | easy       | 14
| 2       | alliance    | medium     | 14
| 3       | alliance    | hard       | 14
| 4       | empire      | easy       | 14
| 5       | empire      | medium     | 14
| 6       | empire      | hard       | 14
| 7       | multiplayer |   -        | 14

### usage
```c++
int sub_558140(int param_1)
{
  int value;
  
  value = get_random(GENERAL_PARAM_7729); // 14
  
  // value1 = std::min(GENERAL_PARAM_7712, std::max(GENERAL_PARAM_7711, value + GENERAL_PARAM_7728));
  value = sub_53c850(value + GENERAL_PARAM_7728, GENERAL_PARAM_7711, GENERAL_PARAM_7712); // 0 - 15
  
  // value1 = std::min(param_1, std::max(GENERAL_PROPERTY_7711, value));
  value = sub_53c850(value, GENERAL_PROPERTY_7711, param_1); // 0 - x
  
  return value;
}
```