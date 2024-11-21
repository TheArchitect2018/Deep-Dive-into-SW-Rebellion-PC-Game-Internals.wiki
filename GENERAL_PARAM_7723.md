### summary
galaxy seeding, core system raw materials, extra

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 5
| 1       | alliance    | easy       | 5
| 2       | alliance    | medium     | 5
| 3       | alliance    | hard       | 5
| 4       | empire      | easy       | 5
| 5       | empire      | medium     | 5
| 6       | empire      | hard       | 5
| 7       | multiplayer |   -        | 5

### usage
```c++
int sub_557e20(int param_1)
{
  int value;
  
  value = get_random(GENERAL_PARAM_7724); // 9

  // value = std::min(GENERAL_PARAM_7712, std::max(GENERAL_PARAM_7711, value + GENERAL_PARAM_7723));
  value = sub_53c850(value + GENERAL_PARAM_7723, GENERAL_PARAM_7711, GENERAL_PARAM_7712);

  // value = std::min(param_1, std::max(GENERAL_PARAM_7711, value));
  value = sub_53c850(value, GENERAL_PARAM_7711, param_1);
  
  return value;
}
```
