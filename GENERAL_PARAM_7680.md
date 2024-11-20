### summary
used in uprising calculations, divisor 

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 2
| 1       | alliance    |  easy      | 2
| 2       | alliance    | medium     | 2
| 3       | alliance    | hard       | 2
| 4       | empire      | easy       | 2
| 5       | empire      | medium     | 2
| 6       | empire      | hard       | 2
| 7       | multiplayer |   -        | 2

### usage

```c++
int sub_5582e0(int param_1, int param_2, int param_3)
{
  if ((param_3 != 0) && (param_2 == 2)) {
    return param_1 * GENERAL_PARAM_7680;
  }
  return param_1;
}
```

```c++
int sub_558760(int param_1, int param_2, int param_3, int param_4, int param_5)
{
  int value;
  
  value = sub_5587d0(param_2); // GENERAL_PARAM_7761, GENERAL_PARAM_7762

  if ((param_3 != 0) && (param_1 == 2)) {
    value = value / GENERAL_PARAM_7680; // 2
  }

  if ((param_4 != 0) && (param_5 != 0)) {
    value = value * GENERAL_PARAM_7682; // 2
  }
  return value;
}
```

also used in [UPRIS1TB.DAT](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/UPRIS1TB.DAT) and  [UPRIS2TB.DAT](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/UPRIS2TB.DAT)
