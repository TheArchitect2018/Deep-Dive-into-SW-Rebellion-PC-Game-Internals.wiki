### summary
galaxy seeding, rim raw material, extra

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 1
| 1       | alliance    | easy       | 1
| 2       | alliance    | medium     | 1
| 3       | alliance    | hard       | 1
| 4       | empire      | easy       | 1
| 5       | empire      | medium     | 1
| 6       | empire      | hard       | 1
| 7       | multiplayer |   -        | 1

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