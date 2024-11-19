### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 1
| 1         | alliance    | easy       | 1
| 2         | alliance    | medium     | 1
| 3         | alliance    | hard       | 1
| 4         | empire      | easy       | 1
| 5         | empire      | medium     | 1
| 6         | empire      | hard       | 1
| 7         | multiplayer |    -       | 1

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