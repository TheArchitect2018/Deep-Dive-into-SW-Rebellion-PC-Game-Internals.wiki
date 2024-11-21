### summary
system energy, minimum

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 0
| 1       | alliance    | easy       | 0
| 2       | alliance    | medium     | 0
| 3       | alliance    | hard       | 0
| 4       | empire      | easy       | 0
| 5       | empire      | medium     | 0
| 6       | empire      | hard       | 0
| 7       | multiplayer |   -        | 0

### usage
```c++
int sub_557df0(void) // core
{
  int value;
  
  value = get_random(GENERAL_PARAM_7722); // 4

  // value1 = std::min(GENERAL_PARAM_7714, std::max(GENERAL_PARAM_7713, value + GENERAL_PARAM_7721));
  value = sub_53c850(value + GENERAL_PARAM_7721, GENERAL_PARAM_7713, GENERAL_PARAM_7714);

  return value;
}
```

```c++
int sub_5580f0(void) // rim
{
  int value1;
  int value2;
  
  value1 = get_random(GENERAL_PARAM_7727); // 9
  value2 = get_random(GENERAL_PARAM_7726); // 4

  // value1 = std::min(GENERAL_PARAM_7714, std::max(GENERAL_PARAM_7713, value2 + GENERAL_PARAM_7725 + value1));
  value1 = sub_53c850(value2 + GENERAL_PARAM_7725 + value1, GENERAL_PARAM_7713, GENERAL_PARAM_7714);

  return value1;
}
```

see also [RESRCTB.DAT](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/RESRCTB.DAT)
