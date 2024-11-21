### summary
galaxy seeding, rim system energy, extra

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