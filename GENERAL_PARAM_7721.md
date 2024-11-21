### summary
galaxy seeding, core system energy, extra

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

int sub_557df0(void)
{
  int value;
  
  value = get_random(GENERAL_PARAM_7722) + GENERAL_PARAM_7721; // 4 + 10

  // value = std::min(GENERAL_PARAM_7714, std::max(GENERAL_PARAM_7713, value));
  value = sub_53c850(value, GENERAL_PARAM_7713, GENERAL_PARAM_7714); // 0 - 15

  return value;
}
