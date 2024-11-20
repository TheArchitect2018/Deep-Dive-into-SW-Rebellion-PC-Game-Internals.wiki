### summary
unknown, multiplier

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 5
| 1       | alliance    | easy       | 5
| 2       | alliance    | medium     | 5
| 3       | alliance    | hard       | 5
| 4       | empire      | easy       | 5
| 5       | empire      | medium     | 5
| 6       | empire      | hard       | 5
| 7       | multiplayer |   -        | 5

### usage
```c++
uint sub_5587a0(int param_1, int param_2)
{
  uint uVar1;
  
  uVar1 = sub_53c880((100 - param_2 * GENERAL_PARAM_7685) - param_1 * GENERAL_PARAM_7684);
  
  return uVar1;
}

uint sub_53c880(int param_1)
{
  return param_1 & (param_1 < 0) - 1;
}
```
