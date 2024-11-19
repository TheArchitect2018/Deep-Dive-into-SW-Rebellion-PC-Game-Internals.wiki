### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 6
| 1         | alliance    | easy       | 6
| 2         | alliance    | medium     | 6
| 3         | alliance    | hard       | 6
| 4         | empire      | easy       | 6
| 5         | empire      | medium     | 6
| 6         | empire      | hard       | 6
| 7         | multiplayer |    -       | 6

### usage
```c++
uint sub_55b1c0(int *param_1)
{
  int random;
  
  random = get_random(GENERAL_PARAM_6172); // 6
  *param_1 = random + GENERAL_PARAM_6171;  // 1
  return 1;
}
```

see [GENERAL_PARAM_6158](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_6158)