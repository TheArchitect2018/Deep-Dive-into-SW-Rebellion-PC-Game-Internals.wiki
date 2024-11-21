### summary
galaxy seeding, rim system energy, random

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
int sub_5580f0(void)
{
  int value1;
  int value2;
  
  value1 = get_random(GENERAL_PARAM_7727); // 9
  value2 = get_random(GENERAL_PARAM_7726); // 4

  // value1 = std::min(GENERAL_PARAM_7714, std::max(GENERAL_PARAM_7713, value2 + GENERAL_PARAM_7725 + value1));
  value1 = sub_53c850(value2 + GENERAL_PARAM_7725 + value1, GENERAL_PARAM_7713, GENERAL_PARAM_7714); // 0 - 15

  return value1;
}
```