### summary
unknown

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
int sub_558360(int param_1, int param_2, int param_3)
{
  if ((param_3 != 0) && (((param_2 == 1 && (0 < param_1)) || ((param_2 == 2 && (param_1 < 0)))))) {
    return param_1 / GENERAL_PARAM_7681;
  }
  return param_1;
}
```