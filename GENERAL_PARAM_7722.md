### summary
galaxy seeding, core system energy, random

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 4
| 1       | alliance    | easy       | 4
| 2       | alliance    | medium     | 4
| 3       | alliance    | hard       | 4
| 4       | empire      | easy       | 4
| 5       | empire      | medium     | 4
| 6       | empire      | hard       | 4
| 7       | multiplayer |   -        | 4

### usage
```c++

int sub_557df0(void)
{
  int value;
  
  value = get_random(GENERAL_PARAM_7722) + GENERAL_PARAM_7721; // 4 + 10

  // value = std::min(GENERAL_PARAM_7714, std::max(GENERAL_PARAM_7713, value));
  value = sub_53c850(value, GENERAL_PARAM_7713, GENERAL_PARAM_7714); // 0 - 15

  return value;
}

