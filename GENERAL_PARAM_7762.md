### summary
uprising threshold

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | -10
| 1       | alliance    | easy       | -10
| 2       | alliance    | medium     | -10
| 3       | alliance    | hard       | -10
| 4       | empire      | easy       | -10
| 5       | empire      | medium     | -10
| 6       | empire      | hard       | -10
| 7       | multiplayer |   -        | -10

### usage
```c++
int sub_558760(int param_1)
{
  int iVar1;
  
  iVar1 = 0;

  if (param_1 < GENERAL_PARAM_7761) {
    iVar1 = sub_53c8c0(GENERAL_PARAM_7761 - param_1, -GENERAL_PARAM_7762); // 60, 10
  }
  return iVar1;
}

int sub_53c8c0(int value1, int value2)
{
  return (value1 + value2 - 1) / value2;
}
```

see also [GENERAL_PARAM_7680](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/GENERAL_PARAM_7680)